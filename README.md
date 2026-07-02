# 🎭 Humanitzador — Lleva les marques d'IA dels teus textos

> **39 patrons per detectar i eliminar text generat per IA.**  
> Basat en Wikipedia (AI Content Detection, GPTZero, Stylometry, AI Slop)  
> amb adaptació específica per a **català**, **castellà** i **anglès**.

---

## Què és?

**Humanitzador** és una skill per a [Hermes Agent](https://hermes-agent.nousresearch.com) que identifica i elimina les senyals que delaten el text generat per intel·ligència artificial. Transforma prosa plana d'IA en escriptura humana amb veu, imperfeccions naturals i personalitat.

**Inspirat per** [blader/humanizer](https://github.com/blader/humanizer) (MIT, v2.5.1) i la guia [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).

Humanitzador **no** és un fork ni una versió derivada — és un projecte propi que:
- Incorpora **català i castellà** com a ciutadans de primera classe
- Afegeix patrons específics per a aquests idiomes (muletillas, gerundis finals, pronoms febles, apòstrofes)
- Aporta conceptes de **perplexity i burstiness** (GPTZero)
- Inclou patrons de **veu i personalitat** (anécdotes, emocions, registre, cultura pop)

## 📋 Fonts

| Font | Què aporta |
|------|-----------|
| [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) | 29 patrons originals (WikiProject AI Cleanup) |
| [Wikipedia: Artificial intelligence content detection](https://en.wikipedia.org/wiki/Artificial_intelligence_content_detection) | Repetició, gramàtica perfecta, transicions formulaiques |
| [Wikipedia: GPTZero](https://en.wikipedia.org/wiki/GPTZero) | Perplexity i burstiness |
| [Wikipedia: Stylometry](https://en.wikipedia.org/wiki/Stylometry) | Variació sintàctica, expressions idiosincràsiques |
| [Wikipedia: AI slop](https://en.wikipedia.org/wiki/AI_slop) | Contingut genèric i banal |
| [blader/humanizer](https://github.com/blader/humanizer) | Patrons originals en anglès (MIT) |
| Observació directa | Patrons català/castellà |

## 📋 Els 39 patrons

| Categoria | Patrons |
|-----------|---------|
| **Estructurals** (1-9) | Longitud uniforme, topic sentences, estructura 3-actes, transicions formulaiques, plantilles |
| **Lèxics** (10-20) | Sense col·loquialismes, adverbis -ment, "cal destacar", "cabe señalar", metàfores clixé |
| **Sintàctics** (21-28) | Gramàtica perfecta, zero fragments, registre uniforme, sense autocorreccions |
| **Estadístics** (29-32) | Perplexity baixa, burstiness baixa, vocabulari d'alta freqüència |
| **Veu i personalitat** (33-38) | Neutralitat emocional, sense anècdotes, sense cultura pop, falsa neutralitat |
| **Català / Castellà** (39) | Muletilles IA, gerundis finals, apòstrofes, pronoms febles |

## 🚀 Instal·lació

```yaml
# Al config.yaml del teu perfil Hermes
skills:
  external_dirs:
    - /ruta/a/humanitzador
```

O copia el directori a `~/.hermes/profile/<perfil>/skills/creative/`.

## 🎯 Com usar-la

1. **Carrega la skill**: `skill_view(name='humanitzador')`
2. **Passa el text** pels 39 patrons
3. **Humanitza**: aplica les tècniques de cada secció
4. **Verifica** amb el checklist anti-IA
5. **Publica** amb personalitat real

## 📄 Llicència

MIT — vegeu [LICENSE](LICENSE)

## 🙏 Crèdits

- **Siqi Chen** ([@blader](https://github.com/blader)) — autor de l'humanizer original, que va inspirar aquest projecte
- **WikiProject AI Cleanup** — guia "Signs of AI writing"
- **bgta** — patrons català/castellà, perplexity/burstiness, veu i personalitat
