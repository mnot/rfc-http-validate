# rfc-http-validate

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Installation](#installation)
- [Validating HTTP Messages in Markdown](#validating-http-messages-in-markdown)
- [Validating HTTP Messages in RFC XML](#validating-http-messages-in-rfc-xml)
- [Configuring Structured Type Information for Fields](#configuring-structured-type-information-for-fields)
- [Use with I-D-Template](#use-with-i-d-template)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


This is a simple script to validate HTTP messages (possibly containing [Structured Fields](https://httpwg.org/http-extensions/draft-ietf-httpbis-header-structure.html)) in [xml2rfcv3](https://tools.ietf.org/html/rfc7991) documents and [kramdown-rfc](https://github.com/cabo/kramdown-rfc) documents.

It checks that the content of an HTTP message:

* Optionally, starts with a valid HTTP/1.1 request or status line
* Has one or more HTTP/1.1 header field lines, possibly with line folding (so that long lines can be formatted within the constraints of the RFC format)
* Optionally, has a response body, separated from the header fields with a single empty line

For HTTP/2-style diagrams, start with a pseudo-header and separate field
names from values with an equals sign, as in [RFC 9218](https://www.rfc-editor.org/rfc/rfc9218.html#section-4.2).

~~~ http-message
:method = GET
:scheme = https
:authority = docs.example
:path = /guide
priority = u=2
~~~

The validator checks methods, status codes and configured Structured Fields.
It does not check that every required pseudo-header is present.

For HTTP/1.1, the validator checks the request method or response status code and the version identifier. It does not validate the request URL.

Header fields will be validated for general syntax. Additionally, header field names that are configured with structured type information (see below) will be validated according to that type.

The body, if present, is currently ignored (i.e., the `Content-Length` is not checked).

If an [RFC8792](https://www.rfc-editor.org/rfc/rfc8792.html) `\\` wrapping header is present, lines will be unwrapped first (i.e., before unfolding, as per above). This is useful for long lines with binary content (which cannot contain whitespace); e.g.,

~~~ xml
<sourcecode type="http-message">
# NOTE: '\' line wrapping per RFC 8792

Signature: sig1=:K2qGT5srn2OGbOIDzQ6kYT+ruaycnDAAUpKv+ePFfD0RAxn/1BUe\
    Zx/Kdrq32DrfakQ6bPsvB9aqZqognNT6be4olHROIkeV879RrsrObury8L9SCEibe\
    oHyqU/yCjphSmEdd7WD+zrchK57quskKwRefy2iEC5S2uAH0EPyOZKWlvbKmKu5q4\
    CaB8X/I5/+HLZLGvDiezqi6/7p2Gngf5hwZ0lSdy39vyNMaaAT0tKo6nuVw0S1MVg\
    1Q7MpWYZs0soHjttq0uLIA3DIbQfLiIvK6/l0BdWTU7+2uQj7lBkQAsFZHoA96ZZg\
    FquQrXRlmYOh+Hx5D9fJkXcXe5tmAg==:
</sourcecode>
~~~


## Installation

[pipx](https://pipx.pypa.io/stable/) is recommended:

> pipx install rfc-http-validate


## Validating HTTP Messages in Markdown

In Markdown, all you need to do is adorn your messages with `http-messsage`; for example:

~~~~
~~~ http-message
HTTP/1.1 200 OK
Foo: bar, baz
~~~
~~~~

Then, run:

> rfc-http-validate my-draft.md


## Validating HTTP Messages in RFC XML

In XML, this script examines all `sourcecode` and `artwork` elements; when one has a `type` of
`http-message`.

For example,

~~~ xml
<sourcecode type="http-message">
Foo: bar; baz
Foo: one,
     two
</sourcecode>
~~~

Then, run:

> rfc-http-validate my-draft.xml

Note that in your XML, there **must not be any whitespace** at the start of lines, unless they're continuation of previous lines (folding, as seen above).



## Configuring Structured Type Information for Fields

By default, the types of existing Structured Fields (including those that are compatible with Structured Fields; see [Retrofit Structured Fields for HTTP](https://datatracker.ietf.org/doc/draft-ietf-httpbis-retrofit/)) are known. Type information for other fields can be added on the command line or through a file.

To pass a type on the command line, use the `--list`, `--dictionary` or `--item` arguments as appropriate, followed by the field name. For example:

> rfc-http-validate --list Foo --list Bar --item Baz my_draft.xml

Here, `Foo` and `Bar` will be validated as Structured Lists, while `Baz` will be validated as a Structured Item.

Alternatively, you can collect this information in a JSON file, with the top-level object keys being field names, and their values being `list`, `dict` or `item` as appropriate. Thus, the configuration in the example above could be expressed in a JSON file `sf.json` as:

~~~ json
{
  "Foo": "list",
  "Bar": "list",
  "Baz": "item"
}
~~~

... and passed to the script like this:

> rfc-http-validate --map sf.json my_draft.xml


## Use with I-D-Template

To automatically lint files with MT's [I-D-Template](https://github.com/martinthomson/i-d-template):

1. Add `rfc-http-validate` to `requirements.txt` (creating it if necessary)
2. Add a `sf.json` file containing the field(s) your draft uses mapped to one of `item`, `list`, or `dict`
3. Add the following to `Makefile`:

~~~ Makefile
lint:: http-lint

rfc-http-validate ?= rfc-http-validate
.SECONDARY: $(drafts_xml)
.PHONY: http-lint
http-lint: $(addsuffix .http-lint.txt,$(addprefix .,$(drafts)))
.PHONY: .%.http-lint.txt
.%.http-lint.txt: %.xml $(DEPS_FILES)
	$(trace) $< -s http-lint $(rfc-http-validate) -q -m sf.json $<
	@touch $@
~~~
