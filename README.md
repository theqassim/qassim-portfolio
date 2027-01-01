# Qassim Ahmed — Portfolio

Live site: https://theqassim.github.io/qassim-portfolio/

A static, bilingual portfolio for Qassim Ahmed — app developer from Cairo
building offline POS, menus, stocktake, accounts and business systems with
AI tools. It includes Buddy, a speaking chrome guide with recorded English
and Egyptian Arabic lines.

## Assets

The binary assets (images, Buddy voice recordings and CV PDFs) are stored
as text-encoded copies in `assets/*.b64`, because the upload route used to
publish this version cannot carry binary files directly. The page decodes
those copies in the browser, so the portrait, screenshots, Buddy's voice
and CV downloads work on GitHub Pages as they do in the original. The real
binary files can be restored at any time by base64-decoding each
`assets/*.b64` file to the same name without the `.b64` suffix.
