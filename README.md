# EduConnect — Portal Escolar

Projeto demonstrativo de um portal escolar, desenvolvido com HTML, CSS e JavaScript.

## Ambientes disponíveis

- **Aluno:** visão geral, boletim, provas, atividades e comunicados.
- **Professor:** consulta alunos cadastrados e registra notas por disciplina e período.
- **Secretaria:** cria contas de alunos e professores, gera matrículas e senhas iniciais e consulta os cadastros.

## Acessos demonstrativos

| Perfil | Usuário | Senha |
|---|---|---|
| Aluno | `davi@gmail.com` | `123456` |
| Secretaria | `secretaria` | `123456` |
| Professor | `professor` | `123456` |

A secretaria pode criar novas contas dentro do painel. O sistema gera uma matrícula numérica e uma senha inicial numérica. Novas contas e notas são guardadas no `localStorage` do navegador em que foram criadas.

## Limitações importantes

Este projeto é somente um **protótipo de frontend**. O armazenamento local não sincroniza informações entre celulares ou computadores, pode ser apagado pelo navegador e não protege credenciais. Como o GitHub Pages publica arquivos estáticos, qualquer pessoa pode examinar o código. Não cadastre dados reais de estudantes nem use senhas verdadeiras.

Para transformar o projeto em um sistema escolar real, será necessário criar um backend (por exemplo, Node.js), banco de dados, autenticação segura, controle de permissões e validação de dados no servidor.

## Publicação

O site deve ser publicado pelo GitHub Pages usando **Settings → Pages → Deploy from a branch → main → /(root)**.
