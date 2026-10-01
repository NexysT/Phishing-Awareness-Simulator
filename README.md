<picture>
  <source media="(max-width: 600px)" srcset="./assets/cover-mobile.svg">
  <img src="./assets/cover.svg" alt="Phishing Awareness Simulator — NexysT. Security awareness." width="100%">
</picture>



# Phishing Awareness Simulator

Conceito de formação em cybersecurity que usa mensagens fictícias para trabalhar a identificação de sinais de phishing e engenharia social. O percurso proposto liga a observação do cenário, a decisão do formando e o feedback pedagógico.

**NexysT · Security awareness · Simulação controlada · Documentação e demonstração visual**

[English](./README.en.md) · [Demonstração](#demonstração) · [Conceito](#conceito-de-formação) · [Âmbito](#âmbito-e-tecnologias)

## Demonstração

<p align="center">
  <img src="./demo.gif" alt="Demonstração visual do conceito Phishing Awareness Simulator" width="100%">
</p>

O GIF apresenta o conceito visual documentado. Este repositório contém documentação e recursos gráficos; não inclui uma versão executável da aplicação, um comando de instalação ou um ambiente interativo disponível para experimentar.

## Conceito de formação

O projeto foi documentado para um contexto organizacional, com referências visuais a ambientes de comunicação familiares. O objetivo é treinar a atenção ao remetente, ao contexto, a pedidos inesperados e ao destino de links, através de um percurso de quatro etapas:

1. **Reconhecer:** observar uma mensagem fictícia numa interface familiar.
2. **Questionar:** avaliar remetente, urgência, pedidos e destino de links.
3. **Decidir:** registar a avaliação do cenário proposto.
4. **Aprender:** compreender os sinais que justificam a resposta e os cuidados aplicáveis.

### Contextos previstos

| Ambiente simulado | Foco do exercício |
| :--- | :--- |
| Email com interface inspirada em Outlook | Remetente, assunto, anexos e páginas de destino. |
| Mensagens com interface inspirada em Teams | Confiança entre colegas, contexto profissional e pedidos inesperados. |
| Mensagens com interface inspirada em WhatsApp | Números desconhecidos, urgência e pedidos por mensagem. |

São contextos descritos na documentação do projeto. O repositório não contém as interfaces de terceiros nem uma versão executável de cada cenário.

### Organização funcional descrita

| Área | Conceito documentado |
| :--- | :--- |
| Salas | Formação em grupos ou campanhas com aprovação de participantes. |
| Casos | Banco de perguntas por tema e dificuldade. |
| Reforço | Nova avaliação de um cenário após feedback. |
| Estatísticas | Resumo de resultados por pessoa, pergunta e sala. |
| Administração | Gestão do conteúdo e dos acessos prevista na documentação original. |

A especificação original organiza os grupos de dificuldade em **5, 6 e 7 casos**, respetivamente. Estes valores descrevem a organização pretendida e podem evoluir com o projeto.

## Âmbito e tecnologias

~~~text
Phishing-Awareness-Simulator/
├── README.md        Apresentação e documentação
├── README.en.md     Documentação em inglês
├── demo.gif         Demonstração visual
└── assets/
    ├── cover.svg    Capa do projeto
    └── flow.svg     Percurso pedagógico
~~~

**Frontend, backend, base de dados, scripts de deploy e ambiente de demonstração interativo não estão incluídos.** Os materiais disponíveis documentam o conceito; não permitem verificar a implementação da aplicação.

A documentação anterior identifica **Next.js, React, TypeScript, Tailwind CSS e Supabase** como tecnologias previstas. Sem o código-fonte, não é possível confirmar dependências, versões, configuração ou estado do deploy a partir deste repositório.

### Privacidade e utilização responsável

Uma implementação de sensibilização deve usar casos fictícios, definir regras claras para os dados de participação e evitar a recolha de passwords ou códigos reais durante o treino. Os materiais destinam-se a explicar um cenário educativo e não representam serviços oficiais das plataformas citadas.

### Próximos passos documentados

- Documentar um percurso de formação completo com casos fictícios.
- Acrescentar capturas de ecrã explicadas e contexto de cada demonstração.
- Preparar código publicável, caso exista autorização e seja possível remover informação organizacional sensível.
- Definir critérios de acessibilidade e privacidade para uma implementação distribuível.

[NexysT](https://github.com/NexysT)
