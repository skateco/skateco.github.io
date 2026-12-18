+++
title = 'Edit'
date = 2026-12-18T12:00:00+01:00
draft = false
type = 'docs'
weight = 1
+++

`skate edit` opens a resource in your editor and applies it when you save, like `kubectl edit`.

```shell
skate edit deployment nginx -n my-app
skate edit deploy/nginx -n my-app
skate edit secret test -n my-app    # asks for the sudo password
```

<!--more-->

## How it works

- The editor is `$KUBE_EDITOR`, else `$EDITOR`, else `vi`. A value like `code --wait` works.
- You see the manifest as you applied it, without skate's additions or status.
- Save and quit to apply. The apply is the same as `skate apply`.
- Save without changes (or empty the file) and nothing is applied:
  ```text
  Edit cancelled, no changes made.
  ```
- Kind names take the same short forms as `skate get`: `cm`, `deploy`, `sts`, `ds`, `svc`, `pvc`, ...
- Nodes and Namespaces can't be edited.

## Errors

If the file doesn't parse, or the apply fails, the editor opens again with the error at the top:

```yaml
# The edit failed: ...
apiVersion: apps/v1
kind: Deployment
...
```

Fix it and save again. Save the same content again to give up; skate keeps the file and
prints its path so your changes aren't lost.

You can't change the kind, name or namespace in the editor.

## Conflicts

If someone else changes the resource while your editor is open, nothing is applied:

```text
the object has been modified; please apply your changes to the latest version and try again
```

Run `skate edit` again to start from the latest version.

## Secrets

A Secret shows its real values, base64-encoded in `data`, as kubectl does. Skate reads them over
the admin credentials, so it asks for the sudo password. See
[Security](../../security/#the-sudo-password).

```shell
skate edit secret test -n my-app
```

- Values you don't touch are applied exactly as they were.
- Remove a key to remove it; add `stringData` to add plain-text values.
- The values only ever exist in memory and in the edit file. Nothing is cached or logged.

## The edit file

- It's created with mode `0600` in a new `0700` directory in your temp directory.
- It's removed when you're done, cancel, hit an error, or press Ctrl-C after the editor closes.
- When you give up after an error, it's kept, except for Secrets: that file is always removed.
- Ctrl-C inside the editor goes to the editor, not to skate.
