# Dose em Dia 💚

Aplicativo web responsivo e instalável (PWA), desenvolvido como demonstração acadêmica do **Caso 1 — Gestão de Medicamentos para Idosos**.

## Prévia da interface

| Computador | Celular |
|:---:|:---:|
| ![Prévia desktop](preview-desktop.png) | ![Prévia mobile](preview-mobile.png) |

## Funcionalidades

- Painel diário com horários, doses confirmadas, atrasadas e futuras.
- Cadastro manual de medicamentos e simulação de leitura de código de barras.
- Confirmação de tomada com bloqueio de registro duplicado no mesmo dia.
- Simulação de lembrete em dez minutos e central de avisos.
- Histórico de registros e painel do cuidador (visão local demonstrativa).
- Dados salvos no `localStorage` do navegador e layout responsivo para computador, Android e iOS.
- PWA com manifesto e cache para consulta offline depois da primeira visita.

## Executar localmente

Sem bibliotecas nem instalação de pacotes. Na pasta do projeto, execute:

```bash
python -m http.server 5500
```

Abra `http://localhost:5500/` no navegador. Também funciona com a extensão **Live Server** do VS Code. Não use apenas um duplo clique no HTML para testar a instalação PWA.

## Publicar pelo GitHub

1. Crie um repositório `dose-em-dia` no GitHub.
2. Envie **o conteúdo desta pasta** para a raiz do repositório.
3. Em **Settings > Pages > Build and deployment**, escolha **GitHub Actions**.
4. O workflow `.github/workflows/pages.yml` publica automaticamente quando você envia alterações à branch `main`.
5. A URL deverá ser `https://SEU-USUARIO.github.io/dose-em-dia/` após o deploy, se o nome do repositório for esse.

### Alternativa usando o terminal

```bash
git init
git add .
git commit -m "Primeira versão do Dose em Dia"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/dose-em-dia.git
git push -u origin main
```

Crie primeiro o repositório remoto vazio e substitua `SEU-USUARIO` por seu login.

## Limitações e segurança

**Protótipo acadêmico, não destinado a uso clínico real.** Os medicamentos apresentados são exemplos fictícios. A confirmação registra apenas o que o usuário declara, não verifica a ingestão. Leitura de código de barras, notificações e contato com cuidadores são simulados. O cuidador vê somente o estado deste navegador; não existe sincronização remota ou backend. Nunca coloque dados reais de pacientes ou chaves em repositórios públicos. Para um produto real, são necessários autenticação, sincronização segura, consentimento, LGPD, testes de acessibilidade e avaliação clínica.
