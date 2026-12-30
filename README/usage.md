Import the module in the configuration of the site or module:

```yaml
module:
  imports:
    - path: github.com/faetools/module-helpers
```

A shortcode that others may be nested in renders its content with `nested-inner`:

```go-html-template
<div class="box">{{ partial "nested-inner" (dict "Inner" .Inner "Page" .Page) }}</div>
```

It renders the content piece by piece, split at empty lines. What needs one within it comes apart, such as a code block with an empty line, or a link whose address is given further down.

A partial that takes different kinds of values tells them apart with `type`:

```go-html-template
{{ $type := partial "type" . }}
{{ if eq $type "site" }}
	…
{{ else if eq $type "page" }}
	…
{{ else if eq $type "image" }}
	…
{{ end }}
```
