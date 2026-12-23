# EIR_git: Materialien zur Einführung in das Recht

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22932556.svg)](https://doi.org/10.5281/zenodo.22932556)

Herzlich willkommen im Repository für das Modul **Einführung in das Recht** im Studiengang Digitale Gesellschaft (Bachelor of Science) an der Technischen Hochschule Würzburg-Schweinfurt (THWS). Alle Infos zum Studiengang finden sich unter: https://fiw.thws.de/studium/bachelor-digitale-gesellschaft-bdgd/. 

Dieses Projekt nutzt einen modernen **Single-Source-Publishing-Ansatz** auf Basis von **Quarto**. Aus den hier vorliegenden Markdown-Quelldateien (`.qmd`) werden sowohl interaktive Lernmodule für Moodle als auch statische PDF-Skripte generiert.

## 🎓 Struktur der Lerneinheiten

Das Repository ist in chronologische Einheiten gegliedert, die den Semesterverlauf abbilden: elf Lerneinheiten in dreizehn Skripten, da das Zivilrecht drei Teile umfasst.

Jedes Skript beginnt mit einem Lernziel-Callout und endet mit einem **Abrufteil** aus Glossar und drei Selbstkontrollfragen, von denen mindestens eine auf eine frühere Einheit zurückgreift.

Die Kursstruktur, die Lernziele, die Terminologie-Konventionen und der Prüfmaßstab für Umfang und Lesezeit stehen in `_curriculum.md`.

## 🛠 Interaktive Elemente (Widgets)

Ein besonderes Merkmal dieses Kurses sind die **interaktiven HTML-Widgets**, die direkt in die Skripte eingebettet sind. Sie dienen dazu, komplexe juristische Abwägungen und technische Abläufe spielerisch zu erkunden.

Die Widgets befinden sich im Verzeichnis `/widgets`.

## 🚀 Technischer Stack

- **Framework:** [Quarto](https://quarto.org/)
- **Templates:** https://github.com/c-kraus - Mit großem Dank an Prof. Dr. Christian Kraus!
- **Skills für Gemini/Claude:** https://github.com/c-kraus/claude-code-skills - Mit großem Dank an Prof. Dr. Christian Kraus!
- **Output-Formate:** `moodle-html` und `reader-typst` (beide in jeder `.qmd` deklariert, ein `quarto render` erzeugt HTML und PDF)
- **Widgets:** Vanilla HTML5, CSS3 und JavaScript (Inter UI Font-Stack)

## 📌 Zitation & DOI

Jedes Release dieses Repositories wird auf Zenodo archiviert und erhält eine zitierfähige DOI. Der Badge oben verweist auf die *Concept-DOI*, die immer auf die neueste Version auflöst.

- **Concept-DOI (alle Versionen):** [10.5281/zenodo.22932556](https://doi.org/10.5281/zenodo.22932556)
- **Version SoSe 26 (v1.0.0):** [10.5281/zenodo.22932557](https://doi.org/10.5281/zenodo.22932557)
- **Version SoSe 27 (v2.0.0):** DOI wird mit der Archivierung des Release vergeben.

> Oermann, M. (2027). *Einführung in das Recht: Kursmaterialien* (Version 2.0.0) [Lehrmaterial]. Zenodo. https://doi.org/10.5281/zenodo.22932556

```bibtex
@misc{oermann_eir_2026,
  author       = {Oermann, Markus},
  title        = {Einführung in das Recht: Kursmaterialien},
  year         = {2027},
  version      = {2.0.0},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.22932556},
  url          = {https://doi.org/10.5281/zenodo.22932556}
}
```

## ✍️ Autor

**Prof. Dr. Markus Oermann**  
Professor für Digitale Ethik und Medienrecht  
Fakultät Informatik und Wirtschaftsinformatik  
Technische Hochschule Würzburg-Schweinfurt (THWS)  
[markus.oermann@thws.de](mailto:markus.oermann@thws.de)