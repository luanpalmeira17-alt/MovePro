# MovePro

Plataforma de gestão para consultorias fitness (personal trainers, estúdios e academias). Projeto em desenvolvimento, feito do zero por mim com apoio de IA.

> O código-fonte fica em um repositório privado. Este repositório apresenta o projeto. Posso mostrar o código e o app funcionando em uma conversa.

## Telas

Os dados abaixo são de exemplo (alunos fictícios).

| Painel | Alunos |
| --- | --- |
| <img src="movepro_print_1.png" width="320"> | <img src="movepro_print_2.png" width="320"> |

| Ficha de treino | Biblioteca de exercícios |
| --- | --- |
| <img src="movepro_print_3.png" width="320"> | <img src="movepro_print_4.png" width="320"> |

## O que o sistema faz

- **Alunos:** cadastro com situação (aguardando início, ativa, pausada, encerrada), início da consultoria e vencimento
- **Ficha de treino:** treinos com séries, repetições, carga, descanso, cadência e método por exercício, com publicação em versões
- **Biblioteca de exercícios:** exercícios prontos por categoria (alongamento, mobilidade, dorsais, peito, ombros, braços, pernas e outros) e espaço para vídeo de cada exercício
- **Ficha completa da aluna:** anamnese, avaliações, responsável legal e notas internas só para a equipe
- **Equipe:** convite de profissionais por e-mail e painel por perfil (proprietário e profissionais)
- **Acesso do aluno:** convite de acesso para o aluno ver a ficha publicada
- **Privacidade:** página própria de privacidade dentro do app

## Tecnologias

- Next.js e TypeScript
- Supabase (banco PostgreSQL, autenticação e regras de permissão)
- Testes automatizados (mais de 200 testes) e integração contínua com GitHub Actions
- Publicação na Netlify

## O que aprendi construindo

Segurança e testes não são detalhe. No caminho encontrei e corrigi uma falha de permissão que deixava qualquer usuário logado virar dono de um workspace.

## Status

Em desenvolvimento. Ainda não está à venda.

## Contato

Luan Palmeira, desenvolvedor de sistemas com IA.
LinkedIn: https://www.linkedin.com/in/luan-palmeira-8474ba444/
