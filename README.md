# Lumina Miner

Skill para agentes de IA que minera infoprodutos **low ticket no Brasil** (R$ 9,90 a R$ 97) com sinais de escala na Biblioteca de Anúncios da Meta, confere página e checkout e entrega uma ficha de cada oferta para você modelar a sua versão.

## O que ela faz

- Busca anúncios ativos no Brasil por termos de nicho e de oferta.
- Só aprova ofertas com pelo menos 2 sinais de escala.
- Não inventa número, preço ou link: o que não foi visto sai como "não verificado".
- Meta de 10 ofertas inéditas por dia, com top 3, nichos recorrentes e 1 oferta sazonal.

## Requisito

O agente precisa ter acesso a um navegador.

## Instalação

**OpenBot:** crie um agente chamado Lumina Miner e cole o conteúdo de [`SKILL.md`](SKILL.md) (abaixo do cabeçalho) nas instruções dele, ou peça a um agente para salvar o arquivo como skill.

**Claude Code:**

```bash
git clone https://github.com/HROSHEY/minerador-de-ofertas.git ~/.claude/skills/lumina-miner
```

## Como usar

- `Trazer as 10 melhores ofertas do dia` (pode virar uma rotina diária)
- `Mais desse nicho`
- `Próxima`
- `Modelar oferta 3`

## Aviso

Anúncio ativo não prova venda. Use as ofertas como referência para criar a sua, sem copiar, e respeite os termos das plataformas e os direitos autorais.
