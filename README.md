# rules_js_tar_repro

Works:

```bash
bazel run :xlsx_cli -- --version
```

Fails:

```bash
bazel build //:xlsx_cli_archive
```

> tar: Error reading archive bazel-out/k8-fastbuild/bin/xlsx_cli_archive_mtree.txt: mtree specification has different type for xlsx_cli_/xlsx_cli.runfiles/_main/node_modules/.aspect_rules_js/@cdn.sheetjs.com+xlsx-cli+xlsx-cli-1.1.4.tgz/node_modules/commander
