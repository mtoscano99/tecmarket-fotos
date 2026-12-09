# Logs J2025 (João Pedro) - tarefa de 8-9/dez/2026

Conta ML user_id 3096122049. Trabalho: padronização de capas (5.607), descrições (5.414), pipeline de compatibilidades (525 itens).

Arquivos:
- compat_log.jsonl: registro completo do pipeline de compatibilidades (525 itens: id, título, parsed, created/deleted/kept, status final, resultado).
- compat_skip.jsonl: 76 itens pulados com motivo (42 faixa de anos ampla no título, 31 sem produto no catálogo do ML, 3 motor divergente).
- desc_status_check.jsonl: status verificado em 9/dez ~12:15 dos 193 itens cuja descrição falhou (todos under_review/forbidden).
- forbidden_ids.txt: 193 ids em sub_status forbidden (edição bloqueada pelo ML).
- residual_under_review_ids.txt: 23 itens que ficaram under_review após o pipeline (18 viraram forbidden até 17:40, 5 waiting_for_patch).

Pendências em 9/dez 17:40: 354 picture_download_pending (fila de importação do ML), ~211 forbidden (193+18), 5 waiting_for_patch, 1 foto placeholder em MLB5381760319.
