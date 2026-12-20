# WhatsUp

Ein Ende-zu-Ende-verschlüsselter Messenger für Freunde, als Web-App.

WhatsUp ist [Element Web](https://github.com/element-hq/element-web) mit eigenem Namen, Logo und Farben.
Die Verschlüsselung (Matrix, Olm/Megolm) stammt unverändert aus Element. Nachrichten laufen über den
öffentlichen Matrix-Server `matrix.org` und sind dort nur verschlüsselt gespeichert.

## So entsteht die Seite

Bei jeder Änderung auf `main` (und jeden Montag automatisch) lädt GitHub Actions die neueste
Element-Web-Version, spielt `config.json` und den Ordner `branding/` ein und veröffentlicht alles
über GitHub Pages. Siehe `.github/workflows/deploy.yml`.

| Datei | Inhalt |
| --- | --- |
| `config.json` | Name, Server, Sprache, Farbschema „WhatsUp Dunkel“ |
| `branding/` | App-Symbol, Logo, Hintergrund, Schrift Nunito |

## Lizenz

Element Web steht unter der AGPL-3.0. Deshalb ist dieses Projekt öffentlich, und die Anpassungen
stehen unter derselben Lizenz. Die Schrift Nunito steht unter der SIL Open Font License.
