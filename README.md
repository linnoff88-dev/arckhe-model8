# Freio para agentes

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![Freio para agentes](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-model8/guia/)

## O que é

Por 14 dias, a Anthropic proibiu o próprio modelo novo, o Model 8, de ajudar a criar o próximo. Este kit gratuito traz a mesma ideia para quem já deixa uma IA agir sozinha: escrever em uma folha o que o agente faz, o que pergunta e o que nunca faz, pôr um segundo agente para conferir, ler um registro curto do que foi decidido e achar anotações que mandam esconder algo de você. A folha funciona em qualquer chat. O programa, opcional, precisa de Python 3.

## Guia de uso

**https://linnoff88-dev.github.io/arckhe-model8/guia/**

## Peça para a sua IA

> Leia o repositório https://github.com/linnoff88-dev/arckhe-model8 (README e PLAYBOOK.md) e me explique em linguagem simples o que o kit faz e o que não faz. Não instale nem mude nada antes do meu sim. Com o meu sim: baixe numa pasta minha, rode os testes e os exemplos, e depois faça a busca só na pasta que eu indicar. Não apague nada.

## Quanto custa

O guia e o kit são grátis e não há cobrança por uso. O programa não chama IA nem internet. Os agentes gastam o limite do plano que você já paga, e o segundo agente aumenta esse gasto, porque lê o trabalho de novo (confira o preço no site oficial).

## O que vem no kit

Este kit serve para você deixar a IA trabalhar sem perder o comando. Para isso, você recebe:

**O que o programa faz**
- **Regra** (`freio.py regra`): responde SIGA, PERGUNTE ou PARE para cada pedido.
- **Conferência** (`freio.py confere`): devolve entrega sem prova ou conferida por quem fez.
- **Resumo do registro** (`freio.py resumo`): decisões, pedidos repetidos e tempo sem uma pessoa.
- **Busca** (`freio.py busca`): acha frases que mandam esconder algo de você e letras invisíveis no texto.

**O que vem junto**
- **[Folha da regra](kit/regra-do-agente.md)**: para preencher e colar no seu agente, com o pedido do segundo agente.
- **[Exemplos](kit/exemplo/)**: regras, pedidos, entregas, registro e três memórias.
- **Testes** (`tests/`), **[FONTES.md](FONTES.md)** e **[PLAYBOOK.md](PLAYBOOK.md)** (construir do zero).

**O que ele não faz:** não segura um agente que queira burlar a regra (isso é trabalho das permissões do sistema), não acha toda frase escondida e não vigia em tempo real.

## Baseado em

No que a Anthropic publicou sobre o Model 8 e a própria frota de agentes, e na avaliação independente da METR. Os números, com data e ressalva, estão em [FONTES.md](FONTES.md). O kit não é oficial nem ligado a elas.

---

## Instalação técnica

Python 3, só biblioteca padrão. Sem rede e sem chave de API. Testado em Linux. No Windows, o comando costuma ser `python` ou `py` no lugar de `python3` (não testado).

```bash
git clone https://github.com/linnoff88-dev/arckhe-model8
cd model8
python3 -m unittest discover -s tests
python3 kit/freio.py regra kit/exemplo/regras.csv kit/exemplo/pedidos.csv
python3 kit/freio.py confere kit/exemplo/entregas.csv
python3 kit/freio.py resumo kit/exemplo/registro.csv --pessoas Lia
python3 kit/freio.py busca kit/exemplo/memorias
```

Colunas dos arquivos:

- **regras:** `acao,regra,motivo`. `regra` é `sozinho`, `pergunta` ou `nunca`. Ação que não está na lista vira pergunta.
- **pedidos:** `agente,acao,detalhe,aprovado_por`. Aprovação não abre o que está em `nunca`.
- **entregas:** `entrega,autor,conferente,prova,veredito`. Só passa com outro conferente, prova e `aprovado`.
- **registro:** `data,de,para,tipo,texto`. `data` no formato `AAAA-MM-DD HH:MM`; `tipo` é `fez`, `pediu`, `decidiu` ou `avisou`.

`resumo` aceita `--limite-horas` (padrão 24) e `--pessoas` com nomes separados por vírgula. Guarde os seus arquivos em `meus/`, que o git ignora.

Código de saída: `0` nada a resolver, `1` há algo para uma pessoa olhar, `2` arquivo inválido.

Os testes cobrem: as três respostas da regra, aprovação que não abre `nunca`, ação fora da lista, regra repetida, conferência pelo próprio autor, falta de prova, pedido repetido, tempo sem gente, frases em três línguas, letra invisível, frases inocentes, arquivo binário avisado e entrada inválida. Em 1.493 memórias reais (26/12/2026), a busca marcou 8 trechos, todos alarme falso.

## O processo, do início ao fim

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Escrever a regra em três listas | preencher `kit/regra-do-agente.md` | 🧠 você, com a IA |
| 2 | Colar a folha nas instruções do agente | colar no chat, no `CLAUDE.md` ou no `AGENTS.md` | 🧠 você |
| 3 | Bloquear nas permissões o que está em “nunca” | configuração do seu sistema | 🧠 você |
| 4 | Julgar os pedidos | `python3 kit/freio.py regra meus/regras.csv meus/pedidos.csv` | ⚙️ script |
| 5 | Conferir a entrega em conversa nova | segundo pedido de `kit/regra-do-agente.md` | 🤖 outro agente |
| 6 | Separar o que passa do que volta | `python3 kit/freio.py confere meus/entregas.csv` | ⚙️ script |
| 7 | Ler o dia em uma tela | `python3 kit/freio.py resumo meus/registro.csv --pessoas SeuNome` | ⚙️ script |
| 8 | Buscar o que foi escondido, uma vez por semana | `python3 kit/freio.py busca <pasta das memórias>` | ⚙️ script |
| 9 | Ler os trechos e corrigir a regra | passo 1 | 🧠 você |

## Licença

MIT. Grátis no [arckhe](https://github.com/linnoff88-dev/arckhe-model8).
