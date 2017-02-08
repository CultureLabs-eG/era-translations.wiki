## Translation Guidelines


## YAML file translations

Some texts are stored in YAML files.

YAML is a human-readable syntax that can be processed by computers as well. It is commonly used for internationalization and localization projects.

A YAML file consists of key-value pairs, e.g.

```yml
---
:de:
  language: Sprache
  interviewers: Interviewteam
  cameramen: Kamerateam
  date_of_interview: Interviewdatum
  some_key: "Some value containing a colon: foo bar"
```

### Guidelines

- Don't edit keys (the part before the colon), they are needed as a reference by the website software.
- Edit the values only
- If a value contains a colon itself, the value needs to be wrapped in *double quotes*, e.g. `some_key: "Some value containing a colon: foo bar"`
- In the subtitle YAML files, please only edit `title` and `text`. Please do not change other values (which are needed for timing the subtitles).

## Markdown Page translations

Markdown is a lightweight markup language. It uses a plain text formatting syntax. It is more human readable   than HTML by adding a few simple syntax rules.
Markdown can be automatically converted to HTML or PDF files.

### Guidelines

- Please don’t edit text between `<%` and `%>`, these are programming instructions that need to remain unchanged. 

Example:

```erb
<% content_for(:right_column) do %>
  On March 12th 1938, Austria was occupied by German troops. The austro-fascist regime, ruling since 1933/34, did not put up military resistance. Besides the occupation from outside, also the Austrian provinces were taken over by an »inner seizure of power« through the Austrian National Socialists. Many did not see the new regime as foreign rule.
  <%= partial 'partials/_resistance_links' %>
<% end %>
```

Here you can change the text (sentence starting with "On March 1th…"), but please keep the lines between `<%` and `%>` unchanged.