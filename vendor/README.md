# 别人写的库

`pdfjs/`：Mozilla 的 PDF.js 6.5.438（npm 包 `pdfjs-dist` 的 `legacy` 版，Apache-2.0），原样拷来，只把 `pdf.min.mjs`、`pdf.worker.min.mjs` 改名成 `pdf.js`、`pdf.worker.js`，没带它跑 PDF 里脚本的那部分。面板在有人加 PDF 附件时才取（`src/24_files.js`），平时不加载。

升级：`npm pack pdfjs-dist@版本`，照上面拷一遍，跑 `node console/tools/files.cjs`，发布时把 `vendor/` 一起拷到 `studio-console`。
