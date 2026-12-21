# Mapa Sênior — Tropa Sênior Ywy Mara Ey

Aplicação web para acompanhamento da progressão pessoal e coletiva dos jovens do Ramo Sênior, organizada por eixos e blocos do novo ciclo.

## Funcionalidades

- **Painel por eixos e blocos:** visualização dos 18 blocos distribuídos entre *Habilidades para a vida*, *Saúde e Bem-Estar*, *Paz e Desenvolvimento* e *Meio Ambiente*, com atividades fixas, variáveis, especialidades e insígnias.
- **Filtros e visão detalhada:** busca por blocos, filtro por jovem, tipo de item, status de marcação e solicitações em aberto.
- **Etapas de progressão:** cálculo automático da etapa de cada jovem (*Escalada*, *Conquista*, *Azimute* e *Escoteiro da Pátria*) com base nos blocos concluídos.
- **Estatísticas e balanço:** painel de blocos concluídos pela tropa e resumo de especialidades e insígnias registradas.
- **Fluxo de solicitações:** jovens podem enviar solicitações de validação; no modo de edição (*Entrar para editar*), a chefia revisa, aprova, recusa ou pede esclarecimentos, além de gerenciar anotações e a lista de jovens.
- **Desfazer/Refazer e exportação:** atalhos `Ctrl+Z` / `Ctrl+Y` no modo de edição, exportação da tabela de acompanhamento (`.xls`) e download de cópia dos dados em JSON.
- **Sincronização entre dispositivos:** persistência compartilhada via Supabase (`mapa_senior_data` e `mapa_senior_requests`) com cache local (`localStorage`).

## Estrutura do repositório

- `index.html` — Aplicação completa (HTML, CSS e JavaScript em arquivo único).
- `supabase_mapa_senior.sql` — Script de criação das tabelas, índice, permissões e políticas RLS no Supabase.

## Como funciona o deploy

A aplicação é um site estático hospedado na Vercel a partir da branch `Ywy-Mara-Ey`, sem etapa de build (Framework Preset: `Other`, Root Directory: `./`).
