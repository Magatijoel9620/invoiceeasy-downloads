# InvoiceEasy Android Downloads

flutter pub get
flutter analyze
flutter test
flutter build apk --release

# Copy and rename the generated APK
cp build/app/outputs/flutter-apk/app-release.apk invoice-easy.apk

# Create GitHub release
gh release create v3.0.0 invoice-easy.apk \
  --repo Magatijoel9620/invoiceeasy-downloads \
  --title "InvoiceEasy v3.0.0" \
  --notes "InvoiceEasy v3.0.0 — UI/UX uplift, responsive improvements, accessibility refinements and subscription experience enhancements."

# APK only — use this if the v3.0.0 release already exists
gh release upload v3.0.0 invoice-easy.apk \
  --repo Magatijoel9620/invoiceeasy-downloads \
  --clobber
