# perto-site architecture

How the static site behaves in the browser and where its demo and counts come from, for whoever maintains it. The page map and hosting are in the [README](../README.md).

## Front-page language

Only the two front pages guess the visitor's language; this is the whole decision, in the order the inline script makes it.

![Which front page opens: the inline language script](diagrams/perto-site-front-page-language.svg)

Source: [`diagrams/perto-site-front-page-language.html`](diagrams/perto-site-front-page-language.html), drawn with the Diagram Design plugin in the Lab Tools Look; edit it there and re-export the SVG.

## QR codes and go/

A QR code never points at wa.me directly; it lands on a go/ page first so the scan is counted:

![A QR scan: count it on go/, then open WhatsApp](diagrams/perto-site-qr-scan.svg)

Source: [`diagrams/perto-site-qr-scan.html`](diagrams/perto-site-qr-scan.html), drawn with the Diagram Design plugin in the Lab Tools Look; edit it there and re-export the SVG.

## assets/site.js

The site's one script is one click listener; this is the order in which it decides what a click means.

![assets/site.js: what one click does](diagrams/perto-site-sitejs-clicks.svg)

Source: [`diagrams/perto-site-sitejs-clicks.html`](diagrams/perto-site-sitejs-clicks.html), drawn with the Diagram Design plugin in the Lab Tools Look; edit it there and re-export the SVG.

## Theme

The theme is the only thing besides the language choice that the site keeps in the browser:

![Theme: unset, light, dark](diagrams/perto-site-theme-states.svg)

Source: [`diagrams/perto-site-theme-states.html`](diagrams/perto-site-theme-states.html), drawn with the Diagram Design plugin in the Lab Tools Look; edit it there and re-export the SVG.

## What GoatCounter counts

Every path the site sends to GoatCounter, and the page that sends it:

![What GoatCounter receives, and from where](diagrams/perto-site-goatcounter-paths.svg)

Source: [`diagrams/perto-site-goatcounter-paths.html`](diagrams/perto-site-goatcounter-paths.html), drawn with the Diagram Design plugin in the Lab Tools Look; edit it there and re-export the SVG.

## Where the demo and screenshots come from

The demo pages and the dashboard screenshots are fixed captures of synthetic data; these are the dates they were taken.

![Where the demo conversations and screenshots come from, by date](diagrams/perto-site-evidence-timeline.svg)

Source: [`diagrams/perto-site-evidence-timeline.html`](diagrams/perto-site-evidence-timeline.html), drawn with the Diagram Design plugin in the Lab Tools Look; edit it there and re-export the SVG.
