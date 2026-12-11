<img src="https://paperlet.ikolvi.com/brand/paperlet-mark.png" alt="Paperlet" width="64">

# Paperlet SDK

[![Copy AI setup prompt](https://paperlet.ikolvi.com/brand/copy-ai-prompt.svg)](https://paperlet.ikolvi.com/docs) &nbsp; [Docs](https://paperlet.ikolvi.com/docs)

PDF viewing, editing, signing and document scanning for Flutter, React Native and the web.
By [Ikolvi](https://paperlet.ikolvi.com).

| Package | Platform |
|---|---|
| [`paperlet`](https://pub.dev/packages/paperlet), [`paperlet_scanner`](https://pub.dev/packages/paperlet_scanner) | Flutter (free) |
| [`paperlet_pro`](https://pub.dev/packages/paperlet_pro), [`paperlet_scanner_pro`](https://pub.dev/packages/paperlet_scanner_pro) | Flutter (commercial) |
| [`@paperlet/react-native`](https://www.npmjs.com/package/@paperlet/react-native) | React Native (commercial) |
| [`@paperlet/web`](https://www.npmjs.com/package/@paperlet/web) | Web (commercial) |

## New in 0.4: content editor and AI connector

Change what is printed on the page itself, not annotations on top of it (Business plan; Flutter Pro, React Native and web):

- Retype a line in place; the PDF's own font is kept when it can write the new text.
- Move, resize and rotate text, images and shapes with smart guides (page edges, margins, other blocks, equal spacing).
- Arrange: align, row, column, grid, distribute, same size.
- Insert text, images, rectangles, ellipses, lines, signatures and marks; duplicate, group, lock, delete.
- Undo and redo, one step per action; `save` writes the edits into the PDF.
- AI connector: your own model (OpenAI, Anthropic or Gemini) gets Paperlet's tools and a description of the page; Paperlet checks each tool call and applies it as one undoable edit.

Guides: [Flutter](https://paperlet.ikolvi.com/docs/flutter) · [React Native](https://paperlet.ikolvi.com/docs/react-native) · [Web](https://paperlet.ikolvi.com/docs/web). Full notes: [changelog](https://pub.dev/packages/paperlet_pro/changelog).

## Videos

<a href="https://youtube.com/shorts/NdJvNLBqSwE"><img src="https://i.ytimg.com/vi/NdJvNLBqSwE/hqdefault.jpg" alt="Paperlet 0.4: edit the PDF itself, with an AI connector" width="240"></a> <a href="https://youtube.com/shorts/DgpstV_Aiqs"><img src="https://i.ytimg.com/vi/DgpstV_Aiqs/hqdefault.jpg" alt="Paperlet Pro tour: annotate, redact, fill, sign and scan" width="240"></a> <a href="https://youtube.com/shorts/pqePymYpcs4"><img src="https://i.ytimg.com/vi/pqePymYpcs4/hqdefault.jpg" alt="Pro scanner: auto-capture, ID cards, cleanup and passports" width="240"></a> <a href="https://youtube.com/shorts/xBv-9LQAOvw"><img src="https://i.ytimg.com/vi/xBv-9LQAOvw/hqdefault.jpg" alt="One SDK for PDFs and document scanning" width="240"></a>

- [Paperlet 0.4: edit the PDF itself, with an AI connector](https://youtube.com/shorts/NdJvNLBqSwE)
- [Paperlet Pro tour: annotate, redact, fill, sign and scan](https://youtube.com/shorts/DgpstV_Aiqs)
- [Pro scanner: auto-capture, ID cards, cleanup and passports](https://youtube.com/shorts/pqePymYpcs4)
- [One SDK for PDFs and document scanning](https://youtube.com/shorts/xBv-9LQAOvw)

## Set up with an AI assistant

Paste one of these into Claude Code, Cursor, Copilot or any coding assistant (the copy button is at the block's top right):

<details><summary>Flutter (free)</summary>

```text
Add Paperlet to this Flutter app: an on-device document scanner and a PDF viewer with annotations.

1. Run: flutter pub add paperlet paperlet_scanner
2. iOS: add NSCameraUsageDescription to ios/Runner/Info.plist and set the iOS deployment target to 15.0 or higher. Android: minSdk 24 or higher.
3. Add a Scan button: final result = await PaperletScanner.scan(output: ScanOutput.pdf); it returns null when the user cancels, otherwise result.pdfPath.
4. Open the PDF in a screen with PaperletToolbar(controller: controller) above Expanded(child: PaperletViewer.file(path, controller: controller)), where controller is a PaperletController, and a Save button that calls controller.saveTo(path).
5. API reference: https://pub.dev/packages/paperlet and https://pub.dev/packages/paperlet_scanner
6. Run flutter analyze and fix any problems.
```

</details>

<details><summary>Flutter Pro</summary>

```text
Add Paperlet Pro to this Flutter app: PDF viewer, forms, signatures, redaction, password protection and a branded document scanner.

1. Run: flutter pub add paperlet paperlet_pro paperlet_scanner_pro
2. iOS: add NSCameraUsageDescription and NSPhotoLibraryUsageDescription to ios/Runner/Info.plist and set the iOS deployment target to 15.0 or higher. Android: minSdk 24 or higher.
3. In main(), after WidgetsFlutterBinding.ensureInitialized(): await PaperletPro.initialize(licenseKey: const String.fromEnvironment('PAPERLET_KEY')); Without a key every feature works and adds a "Paperlet Pro trial" watermark.
4. Add a Scan button: final doc = await PaperletScannerPro.scan(context); it returns null when the user cancels, otherwise doc.pdfPath.
5. Open the PDF in PaperletViewer.file(path, controller: controller) with PaperletToolbar(controller: controller), where controller is a PaperletController, and a Save button that calls controller.saveTo(path).
6. API reference (forms, signing, redaction, encryption): https://pub.dev/packages/paperlet_pro and https://pub.dev/packages/paperlet_scanner_pro
7. Run flutter analyze and fix any problems.
```

</details>

<details><summary>React Native</summary>

```text
Add Paperlet to this React Native app (new architecture): PDF viewer, redaction, stamps, password protection and signing.

1. Run: npm install @paperlet/react-native react-native-nitro-modules, then cd ios && pod install
2. Set the iOS deployment target to 17.0 or higher and Android minSdkVersion to 24 or higher.
3. At startup call initializePaperlet(licenseKey, appId), where appId is the bundle ID / application ID. An empty key works and adds a "Paperlet Pro trial" watermark to paid features.
4. Load a PDF into an ArrayBuffer, open it with openDocument(bytes) and show it with <PaperletView document={doc} revision={revision} />; bump revision after changing the document and call doc.close() when done.
5. API reference: https://www.npmjs.com/package/@paperlet/react-native
6. Build for iOS and Android and fix any errors.
```

</details>

<details><summary>Web</summary>

```text
Add Paperlet to this web app: PDF viewer, redaction, stamps, password protection and signing, running in WebAssembly in the browser.

1. Run: npm install @paperlet/web
2. Load it once: const paperlet = await loadPaperlet(); then paperlet.initialize(licenseKey, location.hostname). An empty key works and adds a "Paperlet Pro trial" watermark to paid features.
3. Let the user pick a PDF file, open it with paperlet.open(new Uint8Array(await file.arrayBuffer())) and render it into a container element with showDocument(element, doc); call view.refresh() after changing the document and doc.close() when done.
4. If the bundler does not copy paperlet.wasm automatically (Vite, webpack 5 and Rollup do), serve it and pass locateFile to loadPaperlet.
5. API reference: https://www.npmjs.com/package/@paperlet/web
6. Build the app and fix any errors.
```

</details>

This repository runs the SDK's CI and hosts its releases. Chat with other developers on [Discord](https://discord.gg/CgRKHQNWYc). Report bugs and ask questions in
[Issues](https://github.com/Ikolvi/paperlet-sdk/issues/new/choose): the bug form asks for framework, platform, SDK version, steps and logs.
