# Gozo para ti y para mí: Lección 11 de Escuela Sabática (Menores)

Lección interactiva para niños de 10 a 12 años, basada en la lección 11 de la *Guía de Estudio de la Biblia de la Escuela Sabática de Menores* (Año C, 4.º trimestre). Tema: el nacimiento de Jesús y el anuncio a los pastores (Lucas 2:1-20).

**Mensaje:** Adoramos a Dios cuando aceptamos el don de su Hijo.

## Qué incluye

- Historia en 3 escenas con las ilustraciones originales y detalles para tocar.
- Juego del versículo para memorizar (Juan 3:16).
- Ordena la historia, preguntas y el acertijo de la semana (Colosenses 1:10-12).
- Misión de domingo a sábado.
- Tarjeta para compartir la buena noticia.
- **Copito**, el corderito mascota, que anima a orar, leer la Biblia y conocer a Dios, y gana estrellas.
- Botones de ayuda (❓) y pistas (💡) en todos los juegos.

## Estructura

```
index.html        página completa (HTML, CSS y JavaScript en un solo archivo)
img/              ilustraciones de las escenas
.nojekyll         GitHub Pages sirve los archivos tal cual
```

No necesita instalar nada ni compilar. Funciona abriendo `index.html` en el navegador.

## Publicar con GitHub Pages

```bash
git init
git add .
git commit -m "Lección 11: Gozo para ti y para mí"
git branch -M main
git remote add origin https://github.com/RicardoVS90/leccion-11-gozo.git
git push -u origin main
```

Después, en GitHub: **Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save**.
La lección queda en `https://ricardovs90.github.io/leccion-11-gozo/`.

## Notas

- Las estrellas de Copito y la misión se guardan en el navegador de cada dispositivo (`localStorage`).
- Las fuentes se cargan desde Google Fonts; sin internet se usan fuentes del sistema.

## Créditos

Ilustraciones y contenido base: Guía de Estudio de la Biblia de la Escuela Sabática de Menores, Año C, 4.º trimestre (ilustraciones de Justinen Creative Group).
Textos de Lucas 2: Reina-Valera 1909 (ortografía actualizada). Juan 3:16: NVI.
Desarrollo: Ricardo Vera, Rickelisoft.
