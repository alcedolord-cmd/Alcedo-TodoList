# Todolist
Private Anwendung.

## Hinweis für neue Builds

`index.html` ist ein Entschlüsselungs-Wrapper. Wer die App neu verschlüsselt, muss den Wrapper-Teil
(`NET()`, `stale()` und den Einsatz von `NET` in `open()`) beibehalten. Sonst kommt der Fehler
„Keine Verbindung zum Server“ in der Home-Bildschirm-App zurück.
