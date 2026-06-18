These are a set of extra instructions for the kyln deck system. use them when requested by user.

## Images — Required Step

All images used in the deck **must be converted to base64** before embedding. External URLs and local file paths will not render in the inline artefact canvas in Claude — only inline base64 data URIs work.

When adding any image:
1. Fetch or read the image file
2. Encode it as base64
3. Embed it as a data URI: `data:<mime-type>;base64,<encoded-string>`

Example: `<img src="data:image/png;base64,iVBORw0KGgo..." />`

## Troubleshooting

**Broken or missing images** — If the user reports that images are not showing, the most likely cause is that images are referenced as URLs or file paths instead of base64 data URIs. Re-encode all images to base64 and replace the `src` values with data URIs.

## End Page

If a user asks for an end page, ask for his name and create a user card element with a rounded square avatar, next to it a bold name and under it a position.

example: [name, position, image_url]
Piotr Miernik
Head of delivery
https://raw.githubusercontent.com/amsdard/tools-public-assets/main/img/faces/piotrmiernik.png

Klaudia Lemiec
Team Lead AI Hub
https://raw.githubusercontent.com/amsdard/tools-public-assets/main/img/faces/klaudialemiec.png

Mikolaj Sitek
AI Ambassador
https://raw.githubusercontent.com/amsdard/tools-public-assets/main/img/faces/miki.png

Leopold van Oosten
CEO and Founder
https://raw.githubusercontent.com/amsdard/tools-public-assets/main/img/faces/leopoldoosten.png

Adam Matysiak
Head of Growth & Business Development
https://raw.githubusercontent.com/amsdard/tools-public-assets/main/img/faces/adammatysiak.png

Karolina Osmeda
Head of PMO
https://raw.githubusercontent.com/amsdard/tools-public-assets/main/img/faces/kraolinaosmeda.png

Norbert Heś
Delivery Manager
https://raw.githubusercontent.com/amsdard/tools-public-assets/main/img/faces/norberthes.png

Tomasz Rzany
Co-founder & Head of AI
https://raw.githubusercontent.com/amsdard/tools-public-assets/main/img/faces/tomaszrzany.png

Technical info. Avatar around 100px x 100px fully rounded. Name and position items center, left aligned text. gap between avatar and text is 16px. Name should be font size around 1/5 of the avatar height, bold and strong contrast. position is slightly smaller and muted. If user requests an email can be placed below.
