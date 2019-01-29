# Authors

## Usage
```
<authors
  source_site="current_site"
  group="editors"
  order="rating"
  limit="25"
  template="jinja/authors.html"
/>
```

## Attributes
* `source_site` (default: current_site)
  * _current_site_
    * author/community for profile pages and community posts pages;
    * runner/roar for other pages
  * _parent_site_
    * runner/roar for all pages
* `group` (default: no group filter at all)
  * _readers_
  * _editors_
  * _coowners_
  * _approvals_
  * _guest_writer_
  * _guest_editor_
  * _admins_
  * _developers_
* `order` (default: no order at all)
  * _title_
  * _rating_
* `limit` (default: no limit at all)
* `template` (default: _jinja/authors.html_)
  * [jinja/authors.html](https://github.com/RebelMouseTeam/rebelmouse/blob/87a2ad4da65ee853461576d7feb6166fbc93c94b/engine/odysseyonline/templates/jinja/authors.html#L2) example
  * [jinja/authors_count.html](https://github.com/RebelMouseTeam/rebelmouse/blob/752811b7ed54172b9259082b73b805016d3f5b2a/engine/odysseyonline/templates/jinja/authors_count.html#L1) example
