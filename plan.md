# Plano | FrancosCorporation

**Regra de limpeza:** ao terminar cada tarefa, apague o que você criou para testar ou gerar (temporários, bancos e volumes de teste, contêineres, imagens, builds, capturas, logs) e confira que saiu; reutilize o mesmo banco de teste; nunca apague o que não criou, dados reais, saves, entregas ou o que outra sessão esteja usando.

Pendências, próximos passos e decisões em aberto.

## Consolidado em 22/12/2026

Extraído dos documentos soltos do projeto; a origem está entre parênteses. Os originais estão em `.quarentena/2026-12-22/FrancosCorporation/` e no histórico do git. Datas e estados são os da época de cada documento.

Nenhuma pendência em aberto. Itens encerrados em 22/12/2026:

- Concluído: a CI de `.github/workflows/lint.yml` (markdownlint e link-check) roda e passa na `main` (docs/MELHORIAS.md)
- Descartado sem execução: a validação `python3 /tmp/validate.py FrancosCorporation`, porque o script era temporário e não existe mais (docs/MELHORIAS.md)
