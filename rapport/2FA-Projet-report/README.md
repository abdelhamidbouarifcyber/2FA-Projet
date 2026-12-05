# Rapport 2FA — Structure du projet

## Structure

```text
report/
├── main.tex
├── references.bib
├── chapters/
│   ├── partie1.tex
│   ├── partie2.tex
│   ├── partie3.tex
│   └── partie4.tex
└── images/
    └── etapes.png
```

## Important

- `main.tex` est le fichier principal : c'est lui qu'il faut compiler.
- Chaque membre modifie uniquement son fichier `chapters/partieX.tex`.
- Ne placez pas `\documentclass`, `\begin{document}` ou `\end{document}` dans les fichiers `partieX.tex`.
- Les packages sont déclarés dans `main.tex`, pas dans les chapitres.
- Ajoutez les nouvelles références dans `references.bib` en évitant les clés dupliquées.
- L'image `images/etapes.png` est l'illustration horizontale du processus OTP.

## Compilation

Avec une installation LaTeX contenant `pdflatex` et `biber` :

```bash
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

Compilez toujours `main.tex`, jamais `partie1.tex` directement.

## État du contenu

- Partie 1 : version simplifiée incluse.
- Parties 2, 3 et 4 : fichiers de départ à compléter par les membres concernés.
