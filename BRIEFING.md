# Painel de Editais — TOPMIX COMERCIAL LTDA

Prospecção de licitações públicas abertas no **PNCP**, filtrada pelos produtos e
serviços dos CNAEs da TOPMIX COMERCIAL LTDA (Vitória da Conquista/BA).

**Painel:** https://leosantana01.github.io/painel-editais-topmix/

---

## O que o painel faz

### 1. Pesquisar editais
O **Estado é o seletor principal**: escolher a UF recorta indicadores, segmentos e a
tabela. Dentro do estado, filtre pelas exigências que delimitam a participação de uma
empresa de pequeno porte:

- exige atestado de capacidade técnica
- exige balanço patrimonial
- exige seguro-garantia de proposta
- exige amostra
- prazo de entrega inferior a 30 dias

Há também o filtro **"Só sem exigência impeditiva"**, que esconde tudo que a TOPMIX
dificilmente consegue atender.

Cada etiqueta colorida traz, ao passar o mouse, o trecho do edital que motivou a
detecção. Legenda:

| Marca | Significado |
|---|---|
| vermelho | o edital exige |
| verde | não exige |
| amarelo "conferir" | a exigência foi remetida ao Termo de Referência |
| cinza "?" | o PDF não pôde ser lido |

### 2. Selecionados para disputa
Clique na estrela ☆ ao lado de um edital para marcá-lo. A aba
**Selecionados para disputa** mostra a pasta de trabalho, com a etapa de cada disputa
e um campo de observação.

As seleções ficam salvas **no navegador**. Use **Exportar seleções** para gerar um
`.json` de backup e **Importar seleções** para recuperá-lo em outro computador.

### 3. Acompanhamento da disputa (etapa registrada à mão)
Para cada edital selecionado você **registra a etapa** em que a disputa está:

1. Publicado
2. Propostas
3. Disputa
4. Julgamento
5. Homologado

Clique em **Registrar etapa** na linha do edital e escolha. Também dá para registrar o
**resultado** (Em disputa, Vencida, Perdida, Desistimos, Revogada, Anulada, Fracassada,
Deserta) e uma **observação** livre.

O PNCP é consultado apenas para **sugerir** a etapa, com um botão *usar*. O órgão
frequentemente não publica o andamento, então nada é preenchido automaticamente — a
palavra final é sua.

### 4. Atualizar a pesquisa
O botão **↻ Atualizar a pesquisa** abre a página do GitHub Actions onde a coleta roda.
É **sob demanda**: nada roda sozinho, nem por agendamento. Ao disparar, o workflow:

1. coleta no PNCP os estados escolhidos;
2. lê o PDF dos editais novos e extrai as exigências;
3. regera o painel e publica neste endereço.

A atualização leva cerca de 20 a 40 minutos (a leitura dos PDFs é a parte demorada).
Recarregue a página depois.

---

## Controle de acesso

O repositório é **público**. Isso é exigência do GitHub Pages no plano gratuito:
tornar o repositório privado **derruba o site** (a página passa a responder 404).

O conteúdo é apenas a lista de licitações do PNCP, que é informação pública — nenhum
dado sigiloso da TOPMIX, nenhuma credencial.

Se em algum momento for necessário restringir o acesso, as opções são:

- manter o repositório privado e hospedar o painel em outro serviço (Netlify, Cloudflare
  Pages) com senha;
- continuar público, mas removendo do HTML os valores estimados e os links dos editais.

Quem pode alterar o repositório: apenas o proprietário (`LEOSANTANA01`) e quem ele
convidar em *Settings → Collaborators*.

---

## Estrutura do repositório

| Arquivo | Papel |
|---|---|
| `index.html` | o painel (arquivo único, autocontido) |
| `.github/workflows/atualizar.yml` | workflow de atualização sob demanda |
| `painel/historico.tar.gz` | base coletada, para não rebaixar tudo a cada rodada |
| `README.md` | este documento |

---

## Manutenção (para quem opera)

O código vive no workspace do assistente, em `scripts/editais/`. Para rodar localmente:

```bash
./scripts/editais/atualizar.sh              # todas as UFs já coletadas
./scripts/editais/atualizar.sh BA MG        # só alguns estados
./scripts/editais/atualizar.sh --novas SP   # inclui estado novo
DIAS=15 ./scripts/editais/atualizar.sh BA   # janela de 15 dias
PUBLICA=0 ./scripts/editais/atualizar.sh    # atualiza sem publicar
```

Fonte: API de Consulta e API de Dados Abertos do PNCP (pncp.gov.br).
Classificação automática por CNAE e leitura do texto do edital — confirme sempre
no documento oficial antes de disputar.
