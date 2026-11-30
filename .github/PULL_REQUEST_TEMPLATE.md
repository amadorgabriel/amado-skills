<!--
Preencha este modelo antes de abrir o PR. Apague cada linha que começa com PREENCHA.
Marque ao menos um tipo e escreva os mesmos nomes em "Tipo marcado".
Na checklist, marque só o que você verificou. No que não se aplica, deixe a caixa vazia e acrescente "(não se aplica)".
O compare do GitHub cola este arquivo sozinho e pode pôr a mensagem do commit acima. A API não cola o modelo: quem abre por API precisa enviar este corpo já preenchido.
-->

## O que muda

<!-- Liste o que entra, sai ou muda. Um ponto por item. -->

PREENCHA:

## Por quê

<!-- Por que esta mudança é necessária agora. Uma ou duas frases. -->

PREENCHA:

## Tipo

<!-- Marque todos os que valem. Pelo menos um. -->

- [ ] Nova skill
- [ ] Ajuste de skill
- [ ] Docs
- [ ] Infra

Tipo marcado: PREENCHA

## Checklist

<!-- Marque com x só o que foi verificado. -->

- [ ] Frontmatter: `name` é igual ao nome da pasta
- [ ] Frontmatter: `description` diz o que a skill faz e quando usar
- [ ] `disable-model-invocation: true` quando a skill for apenas por invocação explícita
- [ ] Doc humana em `docs/<plugin>/<skill>.md` quando a skill está publicada
- [ ] Plugin alterado: `version` nos dois `plugin.json`, e os dois `marketplace.json` atualizados se um plugin entrou ou saiu
- [ ] `claude plugin validate .` passa
- [ ] Nenhum dado pessoal nem link para fora do plugin dentro de `plugins/`
- [ ] `README.md` da raiz e do plugin atualizados
- [ ] Nenhum travessão (U+2014)
- [ ] Testado com `scripts/install.ps1` ou `scripts/install.sh`
