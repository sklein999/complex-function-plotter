# Komplexer Funktionenplotter

Interaktiver Plotter für komplexe Funktionen f(z) als einzelne HTML-Datei (WebGL, keine Abhängigkeiten).
Einfach `index.html` im Browser öffnen.

- **2D:** Domain Coloring – Farbton = arg f(z), wahlweise mit Höhenlinien für |f| und Phase, klassisch (Nullstellen dunkel, Pole hell), reines Phasenportrait oder Re/Im-Gitter.
- **3D:** Fläche über der z-Ebene mit Höhe |f|, log|f|, Re f oder Im f, gefärbt nach arg f; drehbar und zoombar.
- Freie Formeleingabe mit `z`, `i`, `pi`, `e`, Parameter `a` (Schieberegler/Animation), `+ - * / ^`, impliziter Multiplikation und den Funktionen
  `exp log sqrt sin cos tan cot sec csc sinh cosh tanh asin acos atan gamma zeta conj re im abs arg pow(a,b)`.
- Beispiele (u. a. Gamma- und Riemannsche Zeta-Funktion), Zoom/Verschieben per Maus und Touch, Anzeige von f(z) unter dem Mauszeiger.
