# 06 - Proposed corrections, European locales (gpt-luna, 2026-11-29)

Agent-drafted, NOT native-reviewed. "was" values spot-checked by me against blobs (pl `Resume {name}` = "CV {name}", it `and {count} more` = "e {count} Altro", de pager = "{start}– {end} von {total}": all match). Medium-confidence row marked [m]. A starting point only; do not present as authoritative.

| key | ru | de | es | fr | pl | tr |
|---|---|---|---|---|---|---|
| Undo | Отменить | (ok) | (ok) | (ok) | (ok) | Geri al |
| Clear | Очистить | Leeren | Borrar | Effacer | Wyczyść | Temizle |
| Dismiss | Закрыть | Schließen | Cerrar | Fermer | Zamknij | Kapat |
| Saving | Сохранение | Wird gespeichert | Guardando | Enregistrement | Zapisywanie | Kaydediliyor |
| Resume | Возобновить | (ok) | (ok) | (ok) | Wznów | Devam et |
| Resume {name} | Возобновить {name} | (ok) | Reanudar {name} | (ok) | Wznów {name} | Devam et: {name} |
| Transfers | Передачи | Übertragungen | (ok) | (ok) | Transfery | Aktarımlar |
| Drive [m] | Диск | Laufwerk | Unidad | Drive | Dysk | (ok) |
| Skipped | (ok) | Übersprungen | (ok) | (ok) | (ok) | Atlandı |
| Download | (ok) | Herunterladen | (ok) | (ok) | (ok) | İndir |
| Leave drive? | Покинуть диск? | (ok) | ¿Salir de la unidad? | (ok) | Opuścić dysk? | (ok) |
| Move to Trash | (ok) | In den Papierkorb verschieben | (ok) | Déplacer vers la corbeille | Przenieś do kosza | (ok) |
| {start}–{end} of {total} | {start}–{end} из {total} | {start}–{end} von {total} | (ok) | (ok) | (ok) | {start}–{end} / {total} |
| Page {page} of {total} | Страница {page} из {total} | (ok) | (ok) | (ok) | (ok) | Sayfa {page} / {total} |
| and {count} more | и ещё {count} | (ok) | (ok) | et {count} de plus | (ok) | (ok) |
| Files stay unlocked until you lock, sign out or close the app. | (ok) | (ok) | (ok) | (ok) | (ok) | Dosyalar, onları kilitleyene, oturumu kapatana veya uygulamayı kapatana kadar kilitsiz kalır. |

More from luna (same caveat): uk `Undo` Скасувати, `Back` Назад, `Delete` Видалити; nl `Delete` Verwijderen, `Clear` Wissen, `Dismiss` Sluiten; it `Clear` Svuota, `Dismiss` Chiudi, `Move to Trash` Sposta nel cestino; pt-BR/pt-PT `Clear` Limpar, `Dismiss` Fechar, `Move to Trash` Mover para a lixeira / o lixo.

Use in the comment: at most one line offering these as a follow-up PR, if Jeet wants.
