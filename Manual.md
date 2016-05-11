# Introduction #

Simple Java Mail is a lightweight wrapper framework for [Sun's JavaMail](http://java.sun.com/products/javamail/) (javax.mail API) for sending emails over smtp. Simple Java Mail is designed to be as easy to use as possible, while still being able to do everything you want when sending email.

This library has been specifically designed to be RFC compliant and produce e-mails of any complexity that are correctly interpreted by e-mail clients.

[Why Simple Java Mail being RFC compliant is important](RFC_Compliant)

**When using this library, you may refer to the [Javadoc](http://www.javadoc.io/doc/org.codemonkey.simplejavamail/simple-java-mail/3.0.2)** (But really, the example below should probably be enough).

# Example usage #

For most use cases there are only three classes exposed to the public. These are [Email](http://static.javadoc.io/org.codemonkey.simplejavamail/simple-java-mail/3.0.2/org/codemonkey/simplejavamail/Email.html), [Mailer](http://static.javadoc.io/org.codemonkey.simplejavamail/simple-java-mail/3.0.2/org/codemonkey/simplejavamail/Mailer.html) and [MailException](http://static.javadoc.io/org.codemonkey.simplejavamail/simple-java-mail/3.0.2/org/codemonkey/simplejavamail/MailException.html). Simply create and fill an email and then call `mailer.send(yourEmail)` and that's it. Optionally catch runtime MailExceptions.

Here's an example:

```java
final Email email = new Email();

email.setFromAddress("lollypop", "lolly.pop@somemail.com");
email.setSubject("hey");
email.addRecipient("C. Cane", "candycane@candyshop.org", RecipientType.TO);
email.addRecipient("C. Bo", "chocobo@candyshop.org", RecipientType.BCC);
email.setText("We should meet up! ;)");
email.setTextHTML("<img src='cid:wink1'><b>We should meet up!</b><img src='cid:wink2'>");

// embed images and include downloadable attachments
email.addEmbeddedImage("wink1", imageByteArray, "image/png");
email.addEmbeddedImage("wink2", imageDatesource);
email.addAttachment("invitation", pdfByteArray, "application/pdf");
email.addAttachment("dresscode", odfDatasource);

new Mailer("smtp.host.com", 25, "username", "password").sendMail(email);
```

You can also pass in your own preconfigured mail _Session_ instance, so this framework is backwards compatible with whatever you use now.

```java
new Mailer(yourSession).sendMail(email);
```

Another way to create an email is by using the fluent builder interface:

```java
Email email = new Email.Builder()
	.from("lollypop", "lolly.pop@somemail.com")
	.to("C. Cane", "candycane@candyshop.org")
	.to("C. Bo", "chocobo@candyshop.org")
	.subject("hey")
	.text("We should meet up! ;)")
	.build();
```

### Using SSL / TLS ###

Using SSL (and TLS) is easy!

```java
new Mailer("smtp.host.com", 25, "username", "password", TransportStrategy.SMTP_SSL).sendMail(email);
new Mailer("smtp.host.com", 25, "username", "password", TransportStrategy.SMTP_TLS).sendMail(email);
```

Note:
Although I've successfully used SMTP\_SLL with gmail's smtp server, I'm not convinced it works with self-signed ssl certificates as well (such as your own smtp server at home might use). The library may need a tweak to get that working as well. Let me know how this works out for you!

### Adding headers ###

```java
Email email = new Email();
email.addHeader("X-Priority", 2);
```

### Modifying the internal Session instance with Properties ###

You can add extra properties to the internally created Session instance, if you want to do some custom tailoring:

```java
Properties props = new Properties();
props.setProperty("mail.smtp.timeout", 30 * 1000);
props.setProperty("mail.smtp.connectiontimeout", 10 * 1000);

Mailer mailer = new Mailer("smtp.host.com", 25, "username", "password");
mailer.applyProperties(props);
```

### Modifying the internal Session instance directly ###

For emergencies, you can also get a hold of the internal Session instance itself. You should never need this however and if you do it means Simple Java Mail failed to simplify the configuration process for you. Please let us know how we can help alleviate this need.

```java
Mailer mailer = new Mailer("smtp.host.com", 25, "username", "password");
Session session = mailer.getSession();
// do your thing with session
```

### Additional validation Utilities ###

There are some more classes exposed regarding e-mail validation. These classes come from an external small library that is packaged along with Simple Java Mail.

Lookup [email-rfc2822-validator](https://github.com/bbottema/email-rfc2822-validator) (GitHub) for details.

### Signing with DKIM ###

Simple Java Mail also supports signing with [DKIM](http://blog.endpoint.com/2014/04/spf-dkim-and-dmarc-brief-explanation.html) domain keys:

```java
final Email signedEmail = new Email();
signedEmail.signWithDomainKey(privateKey byte[] / File / InputStream, "your_domain.org", "your_selector");
new Mailer(...).sendMail(signedEmail);
```

Simple Java Mail uses [java-utils-mail-dkim](https://github.com/markenwerk/java-utils-mail-dkim) (dependency packaged along) to perform the DNS DKIM record check on the given domain.

# Required libraries #

Also see: [NOTICE.txt](https://github.com/bbottema/simple-java-mail/blob/master/NOTICE.txt)

Because Simple Java Mail builds on the native JavaMail library, it has the same dependencies and adds SLF4J to it.

Simple Java Mail uses a couple of jars that are all opensource. These are the SLF4J library and Sun JavaMail API library (only the smtp sublibraries, version 1.3.2 and up including 1.4.4). It uses the javax.activation package as well, which is shipped with JavaEE or is available as separate package.

  * [JavaMail framework](http://www.oracle.com/technetwork/java/javamail/index.html) (download 1.4.4: [smtp.jar](http://simple-java-mail.googlecode.com/files/smtp-1.4.4.jar), [mailapi.jar](http://simple-java-mail.googlecode.com/files/mailapi-1.4.4.jar))
  * [Activation framework](http://java.sun.com/javase/technologies/desktop/javabeans/jaf/index.jsp) (included in jre1.6, or download [activation.jar](http://simple-java-mail.googlecode.com/files/activation.jar))

# Alternatives #

There are some alternatives around, such as the [Spring mailing framework](http://static.springframework.org/spring/docs/2.0.x/reference/mail.html) or the [Apache Commons Mail](http://commons.apache.org/email/userguide.html). However, Spring works a bit awkward with anonymous subclasses and stuff (and you need Spring in your dependencies), while Apache Commons Mail isn't as simple and straightforward as it could be.

# Roadmap #

  * Nothing! Please provide feature requests.

# Developing Simple Java Mail #

The sourcecode is relatively easy to understand and well commented. When you've checked out the code from the repository, you can run a build using maven. To run the included test class use mvn -add instruction here...-. Make sure you provide some jvm arguments to indicate which smtp server to use for sending emails.

Example:
`java -add instruction here...- -Dhost=smtp.someserver.com -Dport=25 -Dusername=joe -Dpassword=sixpack`

  * [Javadoc](http://www.javadoc.io/doc/org.codemonkey.simplejavamail/simple-java-mail/3.0.2)