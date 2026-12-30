# email

[![BloodPkg](https://bloodpkg.org/badge/sv1ffff/email.svg)](https://bloodpkg.org/pkg/sv1ffff/email/)

Builds a correct mail message and drives the conversation that sends it.

Two pieces that stay separate:

- A message: headers, an optional HTML alternative, attachments, correct CRLF
  line endings, base64 bodies, folded headers, and an RFC 2047 subject when it
  is not ASCII.
- A dialogue: the exact lines an SMTP client sends and the reply codes that
  mean each one worked, as a list you walk through. No socket, no hidden
  state, so the whole exchange can be tested offline.

```
Date: Tue, 29 Dec 2026 19:00:00 +0200
From: Sara Ali <sara@example.com>
To: ali@example.com
Subject: =?UTF-8?B?2KrZgtix2YrYsSDYp9mE2KPYs9io2YjYuQ==?=
Message-ID: <0f9c1a@example.com@blood>
MIME-Version: 1.0
Content-Type: multipart/mixed; boundary="=_0f9c1a@example.com_0"
```

## Install

```sh
blood pkg add email
```

## Use it

This program prints the headers of a message with an Arabic subject and an
attachment, then the lines the client sends. It runs as written, in a package
whose `entry` is `email.main`.

```blood
namespace email

pub fn main() -> u8 needs { std.sys.Stdio } fails { std.sys.IoError } {
    let m = Message.new("sara@example.com", "ali@example.com", "تقرير الأسبوع", "السلام عليكم،\r\nالتقرير في المرفق.\r\n")
    m.from_name = "Sara Ali"
    m.date = "Tue, 29 Dec 2026 19:00:00 +0200"
    m.id = "0f9c1a@example.com"
    m.attachments.push(Attachment.of("report.txt", "text/plain", bytes_of("region, revenue\r\negypt, 1200\r\n")))

    let s = Settings.new("smtp.example.com", "sara@example.com", "ali@example.com", Message.render(m))
    s.user = "sara"
    s.password = "secret"
    let walk = Dialogue.for_message(s)

    let out = std.io.StdoutWriter.new()
    for line in Message.render(m).split("\r\n") {
        if line.is_empty() {
            break
        }
        out.write_str("${line}\r\n")?
    }
    out.write_str("\r\n")?
    let i: u64 = 0
    while i < 8 {
        if Dialogue.next(mut walk) is .Some(step) {
            if !step.line.is_empty() {
                out.write_str("${step.line}\r\n")?
            }
        }
        i += 1
    }
    out.flush()?
    0
}
```

That prints:

```
Date: Tue, 29 Dec 2026 19:00:00 +0200
From: Sara Ali <sara@example.com>
To: ali@example.com
Subject: =?UTF-8?B?2KrZgtix2YrYsSDYp9mE2KPYs9io2YjYuQ==?=
Message-ID: <0f9c1a@example.com@blood>
MIME-Version: 1.0
Content-Type: multipart/mixed; boundary="=_0f9c1a@example.com_0"

EHLO smtp.example.com
STARTTLS
EHLO smtp.example.com
AUTH PLAIN AHNhcmEAc2VjcmV0
MAIL FROM:<sara@example.com>
RCPT TO:<ali@example.com>
DATA
```

## The message

```blood
let m = Message.new(from, to, subject, text)
m.from_name = "Sara Ali"      // display name, encoded if it is not ASCII
m.cc.push("mona@example.com")
m.reply_to = "support@example.com"
m.html = "<b>hi</b>"          // adds a multipart/alternative part
m.date = "Tue, 29 Dec 2026 19:00:00 +0200"
m.id = "abc@example.com"      // the Message-ID, without the brackets
m.attachments.push(Attachment.of("notes.txt", "text/plain", bytes))
Message.render(m)             // the whole message, CRLF, ready for DATA
```

The date and the id are yours to pass. Nothing here reads a clock, so the same
message always renders to the same bytes, which is why the tests can assert on
the exact output.

What it gets right, because these are the parts people get wrong:

- CRLF everywhere, never a bare newline.
- A body that is not ASCII is base64, so an Arabic sentence arrives intact.
- A subject or a display name that is not ASCII becomes `=?UTF-8?B?...?=`.
- Long header values fold at a space, and no line goes past 78 characters.
- `multipart/alternative` when there is HTML, `multipart/mixed` when there are
  attachments, with a closing boundary either way.
- Attachment payloads are base64 in 76 character lines.

## The conversation

`Dialogue.for_message(settings)` returns the steps in order. Each step has a
line to send, the reply codes that mean it worked, and a label:

```blood
let walk = Dialogue.for_message(s)
while Dialogue.next(mut walk) is .Some(step) {
    if !step.line.is_empty() {
        connection.write(step.line + "\r\n")
    }
    let reply = connection.read_reply()
    if !step.expect.contains(reply.code) {
        // the server refused at this label
    }
}
```

The steps: greeting, hello, starttls, hello again, login, sender, recipient
(one per address), body, sent, bye. An empty line means there is nothing to
send, only a reply to check.

Two details that matter:

- `AUTH PLAIN` carries base64 of `\0user\0password`, built for you.
- The body step runs the message through `dot_stuff` and ends with the line
  that is a single dot, the way SMTP needs.

## Tests

```sh
blood test
```

Fourteen tests, offline, no network and no sockets. They render messages and
decode the base64 back to check it is the same text, check the Arabic subject
through the RFC 2047 token, check folding and that no line passes 78
characters, check the boundary structure for HTML and for attachments, and
walk the whole conversation asserting every line and every expected code.

## Limits

- No socket. This package builds the bytes and the steps; the connection is
  yours, because the way you open one depends on your runtime.
- No IMAP, no POP3, no reading a mailbox.
- No signing: no DKIM, no S/MIME. Those need a private key and a canonical
  form of the message that this does not attempt.
- No automatic date or message id. Pass both, and get the same bytes every
  time.
- Attachments are in memory. There is no streaming of a large file.

## License

MIT. See LICENSE.
