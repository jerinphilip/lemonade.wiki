## About

Lemonade's vision is to have a system-wide translation service on Linux. There will be multiple clients which can talk to this service over some form of inter-process-communication (Looks like sockets). Example applications are as follows:

1. A WebExtension, working through native-messaging. A native client can communicate to a running service and obtain translations and meta-data and use it for it's use cases. This could be translating a web-page completely locally, without sending data over the internet.
2. An [Intelligent Input Bus](https://help.gnome.org/misc/release-notes/3.6/i18n-ibus.html.en) (iBus), for system-wide outbound translation (OT). In this case, a layer sits between the user and any desktop applications and converts input text being entered into the application - say the web-browser, a text-editor, a word-processor etc into a target language.
3. An extension to something like a PDF Reader or LibreOffice writer: Right click a text, send it to the translation service. Use the response containing translations and meta-information to provide value to the user. (Popup a dialog indicating translated text? Perhaps replace the entire text with Translated text?)

In addition to this, this repository expects to provision scripts to fetch and update models provisioned by [Bergamot](https://browser.mt/), with opinionated defaults so the clients can start integration seamlessly.