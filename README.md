# Nextil Group — Phishing Awareness Simulator

> Plataforma interna de sensibilização e treino contra phishing, engenharia social e comunicações digitais suspeitas.

<p align="center">
  <img src="./demo.gif" alt="Demonstração do Phishing Awareness Simulator" width="900">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-14-black?style=for-the-badge&logo=nextdotjs" alt="Next.js">
  <img src="https://img.shields.io/badge/React-TypeScript-3178C6?style=for-the-badge&logo=react" alt="React TypeScript">
  <img src="https://img.shields.io/badge/Supabase-Backend-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/Tailwind-CSS-38B2AC?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
</p>

---

## 📌 Visão geral

O **Phishing Awareness Simulator** é uma plataforma web desenvolvida para treinar colaboradores na identificação de comunicações suspeitas em ambientes realistas, como **Outlook**, **Microsoft Teams** e **WhatsApp**.

A plataforma permite criar salas de formação, associar casos por dificuldade, acompanhar respostas, medir desempenho e consultar estatísticas por utilizador, sala e pergunta.

O objetivo é melhorar a cultura de segurança digital da organização através de simulações controladas, educativas e sem risco real para os utilizadores.

---

## 🎯 Objetivo do projeto

Este projeto foi criado para ajudar equipas e organizações a responder a perguntas como:

- Quem identificou corretamente tentativas de phishing?
- Que utilizadores precisam de reforço?
- Que equipas apresentam maior risco perante engenharia social?
- Que sinais de alerta são mais ignorados?
- Que tipologias são mais difíceis: Outlook, Teams ou WhatsApp?
- Como evolui o desempenho dos utilizadores ao longo da formação?

---

## 🧩 Funcionalidades principais

### 👥 Utilizadores

- Registo e login de utilizadores.
- Entrada em salas através de código.
- Aprovação manual pelo administrador.
- Página inicial com salas aprovadas.
- Avatar ou foto de perfil.
- Progresso individual por sala.
- Sistema de pontos.
- Nível global do utilizador.

---

### 🏫 Salas de formação

Cada sala representa uma campanha, equipa, grupo ou nível de formação.

O administrador pode configurar:

- Nome da sala.
- Código único de entrada.
- Dificuldade da sala.
- Cor e visual do cartão.
- Imagem ou thumbnail personalizada.
- Texto da capa.
- Estado ativo ou inativo.
- Modo Reforço.
- Perguntas associadas à sala.

As salas usam quantidades diferentes de casos conforme a dificuldade:

| Dificuldade | Total de casos |
|---|---:|
| Fácil | 5 |
| Médio | 6 |
| Difícil | 7 |

Cada sala mostra apenas perguntas da sua própria dificuldade.

---

## 🧠 Banco de perguntas

O painel de administração inclui um banco de perguntas/casos editável.

Cada pergunta pode conter:

- Código interno.
- Tipologia.
- Dificuldade.
- Título.
- Remetente.
- Email ou handle.
- Relação com o utilizador.
- Prioridade.
- Pontuação.
- Resposta correta.
- Assunto.
- Mensagem ou conteúdo.
- URL falsa.
- Texto do botão ou link.
- Sinais de alerta.
- Explicação simples.
- Explicação técnica.
- Recomendação.

O administrador pode criar, editar e apagar perguntas através de um popup dedicado.

---

## 🧪 Tipologias de simulação

A plataforma suporta diferentes ambientes de comunicação para aproximar a experiência de situações reais do dia a dia.

### Outlook

Casos apresentados como emails recebidos num ambiente visual semelhante a um desktop.

Fluxo típico:

1. O utilizador abre o caso.
2. Surge um ambiente tipo **window/desktop**.
3. Aparece uma notificação estilo Outlook.
4. O ícone Outlook mostra uma badge de nova mensagem.
5. Ao clicar, abre uma interface semelhante ao Outlook.
6. O utilizador analisa o email e responde.

Alguns casos podem abrir um mini site simulado, como uma página falsa estilo Microsoft 365 / Nextil Group.

---

### Microsoft Teams

Casos apresentados como conversas simuladas no Teams.

Fluxo típico:

1. O utilizador abre o caso.
2. Surge o ambiente desktop.
3. Aparece uma notificação do Teams.
4. O ícone Teams mostra uma badge de nova mensagem.
5. Ao clicar, abre uma interface estilo Microsoft Teams.
6. O utilizador avalia a conversa e responde.

---

### WhatsApp

Casos destinados a simular mensagens curtas e engenharia social através de aplicações de chat.

Exemplos de cenários:

- Pedido de códigos de verificação.
- Números desconhecidos.
- Falsos colegas.
- Transferências urgentes.
- Pedidos financeiros.
- Links suspeitos.

---

## 🚩 Sinais de alerta

Cada caso pode ter sinais de alerta associados através de um seletor visual.

Exemplos:

- Urgência.
- Domínio estranho.
- Pedido de password.
- Pedido de dados de acesso.
- Imitação de marca.
- Erro ortográfico.
- Link encurtado.
- Remetente desconhecido.
- Anexo suspeito.
- Linguagem emocional.
- Pedido financeiro.
- Código de verificação.
- Download suspeito.
- Atualização falsa.
- Fatura inesperada.
- Convite suspeito.
- Pedido de IBAN.

---

## 🔁 Modo Reforço

O **Modo Reforço** permite transformar uma sala numa experiência de treino.

Quando está ativo:

- Se o utilizador errar, aparece um aviso para manter a calma e tentar novamente.
- Existe um bloqueio temporário de 6 segundos antes de nova tentativa.
- Se o utilizador acertar, a pergunta fica concluída e bloqueada.

Quando está desligado:

- O utilizador responde apenas uma vez por pergunta.

Este modo permite criar salas de avaliação ou salas de aprendizagem, conforme o objetivo da formação.

---

## 🏆 Pontuação e níveis

Cada pergunta tem uma pontuação configurável.

O nível do utilizador é calculado com base nos pontos globais acumulados.

| Nível | Pontos |
|---|---:|
| Nível 1 | 0–39 |
| Nível 2 | 40–79 |
| Nível 3 | 80–119 |
| Nível 4 | 120+ |

No simulador aparecem:

- Pontos totais.
- Nível atual.
- Progresso da sala.
- Botão para sair da sala.

---

## 📊 Estatísticas

O sistema guarda e apresenta estatísticas detalhadas.

### Por utilizador

- Pontos.
- Nível.
- Total de tentativas.
- Respostas certas.
- Respostas erradas.
- Taxa de acerto.
- Salas em que participou.
- Histórico de respostas.

### Por sala

- Utilizadores aprovados.
- Pedidos pendentes.
- Utilizadores removidos ou em histórico.
- Total de tentativas.
- Acertos e erros.
- Taxa média de acerto.
- Perguntas respondidas.
- Desempenho por utilizador.

Mesmo que um utilizador saia de uma sala ou seja removido pelo administrador, o histórico de respostas continua disponível nas estatísticas.

---

## 🛡️ Painel de administração

O administrador consegue gerir toda a plataforma através de um painel dedicado.

Funcionalidades disponíveis:

- Criar salas.
- Editar salas.
- Ativar ou desativar salas.
- Apagar salas.
- Pesquisar salas.
- Escolher perguntas por sala.
- Gerir banco de perguntas.
- Aprovar ou recusar utilizadores.
- Remover utilizadores de salas.
- Aplicar timeout.
- Consultar estatísticas.
- Gerir perfis de utilizador.
- Aceder a funções ROOT.

---

## 🔐 Área ROOT

A área ROOT é protegida por uma password adicional e permite ações sensíveis.

Funcionalidades ROOT:

- Alterar nome do utilizador.
- Alterar username.
- Alterar foto/avatar.
- Resetar password.
- Adicionar ou remover utilizador de salas.
- Alterar estado do utilizador em salas.
- Apagar utilizador.
- Exportar dados do utilizador em PDF antes da eliminação.

Ao apagar uma conta, o sistema pode exportar um PDF com:

- Salas onde o utilizador esteve.
- Estado em cada sala.
- Pontos.
- Nível.
- Acertos.
- Erros.
- Tentativas.
- Respostas por pergunta.

Depois da eliminação, o username fica disponível para nova utilização.

---

## 🧱 Tecnologias utilizadas

- **Next.js** — framework React para frontend e backend.
- **React** — construção da interface.
- **TypeScript** — tipagem e robustez do código.
- **Tailwind CSS** — estilização da interface.
- **Supabase** — base de dados e armazenamento de dados.
- **Vercel-ready** — preparado para publicação online.

---

## 🚀 Deploy recomendado

A arquitetura recomendada é:

```text
Next.js → Vercel
Base de dados → Supabase
