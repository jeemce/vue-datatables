# @jsmono/vue-datatables

> Dependency curator for DataTables with all official extensions, Vue 3, and Bootstrap 5.

## About This Package

This package is a **dependency curator**, not a widget library. Its purpose is to bundle all official DataTables extensions as a single install command.

When you run:

```sh
npm install @jsmono/vue-datatables
```

You automatically get the following dependencies installed:

| Package | Version | Description |
|---------|---------|-------------|
| `jquery` | ~4 | jQuery 4.x |
| `bootstrap` | ~5 | Bootstrap 5 |
| `jszip` | ~3 | ZIP export support |
| `pdfmake` | ~0.3 | PDF export support |
| `datatables.net-bs5` | ~2.3.8 | DataTables core with Bootstrap 5 |
| `datatables.net-vue3` | ~3.0.7 | DataTables Vue 3 component |
| `datatables.net-autofill-bs5` | ~3.0.0-beta.1 | AutoFill extension |
| `datatables.net-buttons-bs5` | ~4.0.0-beta.1 | Buttons extension (export, copy, print) |
| `datatables.net-colreorder-bs5` | ~3.0.0-beta.1 | Column Reorder extension |
| `datatables.net-columncontrol-bs5` | ~2.0.0-beta.1 | Column Control extension |
| `datatables.net-datetime` | ~2.0.0-beta.1 | DateTime extension |
| `datatables.net-fixedcolumns-bs5` | ~6.0.0-beta.1 | Fixed Columns extension |
| `datatables.net-fixedheader-bs5` | ~5.0.0-beta.1 | Fixed Header extension |
| `datatables.net-keytable-bs5` | ~3.0.0-beta.1 | KeyTable (keyboard nav) extension |
| `datatables.net-responsive-bs5` | ~4.0.0-beta.1 | Responsive extension |
| `datatables.net-rowgroup-bs5` | ~2.0.0-beta.1 | Row Group extension |
| `datatables.net-rowreorder-bs5` | ~2.0.0-beta.1 | Row Reorder extension |
| `datatables.net-scroller-bs5` | ~3.0.0-beta.1 | Scroller (virtual scroll) extension |
| `datatables.net-searchbuilder-bs5` | ~2.0.0-beta.1 | SearchBuilder extension |
| `datatables.net-searchpanes-bs5` | ~2.3.5 | SearchPanes extension |
| `datatables.net-select-bs5` | ~4.0.0-beta.1 | Select (row selection) extension |
| `datatables.net-staterestore-bs5` | ~1.4.3 | State Restore extension |

## Usage

After installation, use `datatables.net-vue3` directly in your Vue 3 components. This package only handles the dependency curation — no custom widgets are provided.

```vue
<script setup>
import DataTable from 'datatables.net-vue3';
import 'datatables.net-bs5/css/dataTables.bootstrap5.min.css';
import 'bootstrap/dist/css/bootstrap.min.css';

const data = [
  [1, 'Row 1', 'Column 2'],
  [2, 'Row 2', 'Column 2'],
];

const columns = ['ID', 'Column 1', 'Column 2'];
</script>

<template>
  <DataTable :data="data" :columns="columns" />
</template>
```

## Customization

For custom needs, you can extend or override any of the installed dependencies. Refer to the official DataTables documentation for customization options.

- [Official DataTables](https://datatables.net/)
- [Vue 3 Integration](https://datatables.net/download/#v3-extensions/vue3)
- [Bootstrap 5 Integration](https://datatables.net/download/#v3-extensions/vue3-extensions)

## Notes

- jQuery version `^4` is required for compatibility with all extensions.
- All DataTables extensions are pinned to stable or beta versions compatible with DataTables v3.
