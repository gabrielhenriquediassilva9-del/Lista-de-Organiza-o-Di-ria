# Minha Rotina

Aplicativo pessoal de tarefas diárias e organização da rotina, em um único arquivo `index.html` (sem dependências). Salva os dados no navegador (localStorage).

## Como publicar no GitHub Pages
1. Crie um repositório novo no GitHub (ex.: `minha-rotina`).
2. Envie o arquivo `index.html` para a raiz do repositório (Add file > Upload files).
3. No repositório, vá em Settings > Pages.
4. Em "Build and deployment", escolha "Deploy from a branch", branch `main`, pasta `/ (root)` e salve.
5. Em alguns minutos o app fica no ar em `https://SEU-USUARIO.github.io/minha-rotina/`.

## Recursos
Tela Hoje, brain dump com prioridades, tarefas recorrentes, áreas com cores, pomodoro, subtarefas, etiquetas, visão da semana, estatísticas, busca, lembretes e backup em JSON.

## Ícone
O app tem ícone próprio (calendário de tarefas com marca de concluído), embutido no `index.html` como favicon, apple-touch-icon e ícones PWA. Os arquivos `icon-192.png`, `icon-512.png` e `apple-touch-icon.png` acompanham o pacote para uso no repositório.

## Notificações no celular (ntfy)
Na aba Progresso, seção "Notificações no celular": instale o app ntfy, assine o código secreto mostrado no app e toque em "Enviar teste agora". Os lembretes das próximas 72h são agendados automaticamente e renovados ao abrir o app.
