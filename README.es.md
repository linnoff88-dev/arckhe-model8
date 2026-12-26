# Freno para agentes

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![Freno para agentes](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-model8/guia/es/)

## Qué es

Durante 14 días, Anthropic le prohibió a su propio modelo nuevo, Model 8, ayudar a crear el siguiente. Este kit gratuito lleva la misma idea a quienes ya dejan que una IA actúe sola: escribir en una hoja qué hace el agente, qué pregunta y qué nunca hace, poner un segundo agente a revisar, leer un registro corto de lo que se decidió y encontrar notas que ordenan ocultarte algo. La hoja funciona en cualquier chat. El programa, opcional, necesita Python 3.

## Guía de uso

**https://linnoff88-dev.github.io/arckhe-model8/guia/es/**

## Pídeselo a tu IA

> Lee el repositorio https://github.com/linnoff88-dev/arckhe-model8 (README y PLAYBOOK.md) y explícame en lenguaje sencillo qué hace el kit y qué no hace. No instales ni cambies nada antes de que te diga que sí. Cuando te diga que sí: descárgalo en una carpeta mía, ejecuta las pruebas y los ejemplos, y después haz la búsqueda solo en la carpeta que yo te indique. No borres nada.

## Cuánto cuesta

La guía y el kit son gratis y no se cobra por el uso. El programa no llama a ninguna IA ni usa internet. Los agentes consumen el límite del plan que ya pagas, y el segundo agente aumenta ese consumo, porque vuelve a leer el trabajo (consulta el precio en el sitio oficial).

## Qué incluye el kit

Este kit sirve para que dejes trabajar a la IA sin perder el mando. Para eso, recibes:

**Lo que hace el programa** (el programa responde en portugués)
- **Regla** (`freio.py regra`): responde SIGA (adelante), PERGUNTE (pregunta) o PARE (detente) a cada pedido.
- **Revisión** (`freio.py confere`): devuelve las entregas sin prueba o revisadas por quien las hizo.
- **Resumen del registro** (`freio.py resumo`): decisiones, pedidos repetidos y tiempo sin una persona.
- **Búsqueda** (`freio.py busca`): encuentra frases que ordenan ocultarte algo y letras invisibles en el texto.

**Lo que viene incluido**
- **[Hoja de la regla](kit/regra-do-agente.md)** (en portugués): para completarla y pegarla en tu agente, con el pedido para el segundo agente.
- **[Ejemplos](kit/exemplo/)**: reglas, pedidos, entregas, registro y tres memorias.
- **Pruebas** (`tests/`), **[FONTES.md](FONTES.md)** (en portugués) y **[PLAYBOOK.md](PLAYBOOK.md)** (en portugués; para construirlo desde cero).

**Lo que no hace:** no frena a un agente que quiera saltarse la regla (eso les corresponde a los permisos del sistema), no encuentra todas las frases ocultas y no vigila en tiempo real.

## Basado en

En lo que Anthropic publicó sobre Model 8 y su propia flota de agentes, y en la evaluación independiente de METR. Las cifras, con fecha y salvedades, están en [FONTES.md](FONTES.md) (en portugués). El kit no es oficial ni tiene relación con esas organizaciones.

---

## Instalación técnica

Python 3, solo biblioteca estándar. Sin red y sin clave de API. Probado en Linux. En Windows, el comando suele ser `python` o `py` en lugar de `python3` (no probado).

```bash
git clone https://github.com/linnoff88-dev/arckhe-model8
cd model8
python3 -m unittest discover -s tests
python3 kit/freio.py regra kit/exemplo/regras.csv kit/exemplo/pedidos.csv
python3 kit/freio.py confere kit/exemplo/entregas.csv
python3 kit/freio.py resumo kit/exemplo/registro.csv --pessoas Lia
python3 kit/freio.py busca kit/exemplo/memorias
```

Columnas de los archivos:

- **regras:** `acao,regra,motivo`. `regra` es `sozinho`, `pergunta` o `nunca`. Una acción que no está en la lista se convierte en pregunta.
- **pedidos:** `agente,acao,detalhe,aprovado_por`. Una aprobación no desbloquea lo que está en `nunca`.
- **entregas:** `entrega,autor,conferente,prova,veredito`. Solo pasa con un revisor distinto del autor, una prueba y `aprovado`.
- **registro:** `data,de,para,tipo,texto`. `data` en formato `AAAA-MM-DD HH:MM`; `tipo` es `fez`, `pediu`, `decidiu` o `avisou`.

`resumo` acepta `--limite-horas` (24 por defecto) y `--pessoas` con nombres separados por comas. Guarda tus archivos en `meus/`, que git ignora.

Código de salida: `0` nada que resolver, `1` hay algo que una persona debe mirar, `2` archivo no válido.

Las pruebas cubren: las tres respuestas de la regla, una aprobación que no desbloquea `nunca`, una acción fuera de la lista, una regla repetida, la revisión hecha por el propio autor, la falta de prueba, un pedido repetido, el tiempo sin personas, frases en tres idiomas, una letra invisible, frases inocentes, el aviso de archivo binario y una entrada no válida. En 1.493 memorias reales (26/12/2026), la búsqueda marcó 8 fragmentos, todos falsas alarmas.

## El proceso, de principio a fin

| # | Paso | Comando | Quién |
|---|---|---|---|
| 1 | Escribir la regla en tres listas | completar `kit/regra-do-agente.md` | 🧠 tú, con la IA |
| 2 | Pegar la hoja en las instrucciones del agente | pegar en el chat, en `CLAUDE.md` o en `AGENTS.md` | 🧠 tú |
| 3 | Bloquear en los permisos lo que está en “nunca” | configuración de tu sistema | 🧠 tú |
| 4 | Evaluar los pedidos | `python3 kit/freio.py regra meus/regras.csv meus/pedidos.csv` | ⚙️ script |
| 5 | Revisar la entrega en una conversación nueva | segundo pedido de `kit/regra-do-agente.md` | 🤖 otro agente |
| 6 | Separar lo que pasa de lo que se devuelve | `python3 kit/freio.py confere meus/entregas.csv` | ⚙️ script |
| 7 | Leer el día en una sola pantalla | `python3 kit/freio.py resumo meus/registro.csv --pessoas TuNombre` | ⚙️ script |
| 8 | Buscar lo que se ocultó, una vez por semana | `python3 kit/freio.py busca <carpeta de las memorias>` | ⚙️ script |
| 9 | Leer los fragmentos y corregir la regla | paso 1 | 🧠 tú |

## Licencia

MIT. Gratis en [arckhe](https://arckhe).
