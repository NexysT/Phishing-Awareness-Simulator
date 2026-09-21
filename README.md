<div align="center">
  <img src="./assets/cover.svg" alt="Phishing Awareness Simulator, projeto de sensibilização em segurança digital" width="100%">
  <br><br>
  <img src="https://img.shields.io/badge/DOMÍNIO-SECURITY%20AWARENESS-60A5FA?style=flat-square&labelColor=132338" alt="Sensibilização">
  <img src="https://img.shields.io/badge/FORMATO-DEMO%20%2B%20DOCUMENTAÇÃO-34D399?style=flat-square&labelColor=132338" alt="Demonstração e documentação">
  <img src="https://img.shields.io/badge/CÓDIGO-NÃO%20PUBLICADO-94A3B8?style=flat-square&labelColor=132338" alt="Código não publicado">
  <h3>Treinar o olhar antes de confiar numa mensagem.</h3>
  <p><a href="#demonstração">Ver demonstração</a> · <a href="#conceito-de-formação">Conceito</a> · <a href="#âmbito-do-repositório">O que está publicado</a></p>
</div>

## Porque desenvolvi este conceito

O **Phishing Awareness Simulator** apresenta uma abordagem à formação em segurança digital baseada em **cenários de comunicação simulados**. A ideia é permitir que uma pessoa observe uma mensagem, identifique sinais de alerta e receba feedback que ajude a compreender a decisão.

O projeto foi documentado para um contexto organizacional e usa referências visuais a ambientes de comunicação familiares. O objetivo pedagógico é promover atenção a pedidos inesperados, remetentes, links e contexto, em vez de depender apenas de uma lista de regras decoradas.

<table><tr>
<td width="50%" valign="top"><h3>01 · Reconhecer</h3><p>Apresentar uma mensagem fictícia numa interface familiar.</p></td>
<td width="50%" valign="top"><h3>02 · Questionar</h3><p>Observar remetente, urgência, pedidos e destino de links.</p></td>
</tr><tr>
<td valign="top"><h3>03 · Decidir</h3><p>Registar a avaliação do cenário proposto.</p></td>
<td valign="top"><h3>04 · Aprender</h3><p>Explicar os sinais que justificam a resposta e os cuidados aplicáveis.</p></td>
</tr></table>

## Demonstração

<p align="center"><img src="./demo.gif" alt="Demonstração visual do Phishing Awareness Simulator" width="900"></p>

O GIF acima é o material de demonstração incluído no repositório. Mostra a apresentação visual do conceito; não representa uma instalação que possa ser executada a partir dos ficheiros aqui publicados.

## Conceito de formação

<img src="./assets/flow.svg" alt="Cenário simulado, observação de sinais, resposta do formando e feedback" width="100%">

### Três contextos previstos

| Ambiente simulado | O que o exercício pretende trabalhar |
| :--- | :--- |
| Email com interface inspirada em Outlook | Remetente, assunto, anexos e páginas de destino. |
| Mensagens com interface inspirada em Teams | Confiança entre colegas, contexto profissional e pedidos inesperados. |
| Mensagens com interface inspirada em WhatsApp | Números desconhecidos, urgência e pedidos por mensagem. |

**Estas são descrições do projeto**, não uma promessa de que o repositório contém as interfaces de terceiros ou uma versão executável de cada cenário.

### Estrutura funcional descrita

| Área | Conceito documentado |
| :--- | :--- |
| Salas | Organização da formação em grupos ou campanhas com aprovação de participantes. |
| Casos | Banco de perguntas por tema e dificuldade. |
| Reforço | Possibilidade de voltar a avaliar um cenário após feedback. |
| Estatísticas | Resumo de resultados por pessoa, pergunta e sala. |
| Administração | Gestão do conteúdo e dos acessos prevista na documentação original. |

Na especificação original, os grupos de dificuldade tinham **5, 6 e 7 casos**, respetivamente. Estes valores descrevem a organização pretendida e podem evoluir com o projeto.

## Âmbito do repositório

> [!IMPORTANT]
> Nesta versão do repositório estão publicados **README, GIF de demonstração e recursos gráficos**. Não estão publicados o frontend, o backend, a base de dados, scripts de deploy ou um ambiente de demonstração interativo. Por isso, não existe um comando de instalação ou um link funcional para experimentar a aplicação a partir deste repositório.

~~~text
Phishing-Awareness-Simulator/
├── README.md        Apresentação do conceito e documentação
├── demo.gif         Demonstração visual
└── assets/
    ├── cover.svg    Capa do projeto
    └── flow.svg     Percurso pedagógico
~~~

### Tecnologias previstas

A documentação anterior identifica **Next.js, React, TypeScript, Tailwind CSS e Supabase** como tecnologias do projeto. Sem o código-fonte no repositório, não é possível confirmar dependências, versões, configuração ou estado do deploy a partir destes ficheiros.

## Privacidade e utilização responsável

Uma plataforma de sensibilização deve usar casos fictícios, gerir dados de participação com regras claras e evitar recolher passwords ou códigos reais durante o treino. Os materiais aqui apresentados destinam-se a explicar um cenário educativo e não a representar serviços oficiais das plataformas citadas.

## Próximos passos

- Documentar um percurso de formação completo com casos fictícios.
- Acrescentar capturas de ecrã explicadas e contexto de cada demonstração.
- Preparar uma versão de código publicável, caso exista autorização e seja possível remover informação organizacional sensível.
- Definir critérios de acessibilidade e privacidade para uma implementação distribuível.

<div align="center"><br><sub>Projeto documentado por <a href="https://github.com/NexysT">Carlos Pereira / NexysT</a> · Segurança digital e aprendizagem</sub></div>
