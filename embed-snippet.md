# Ekliptik Groove einbetten

`DEINE-DEPLOY-URL` durch die echte Live-URL ersetzen,
z. B. `https://ekliptik-groove.vercel.app`.

```html
<section class="ekliptik-groove">
  <h2>Ekliptik Groove</h2>
  <p>Rhythmus als Geometrie — Orbit, Studie, Riff.
     Direkt im Browser spielen, ohne Anmeldung.</p>

  <iframe
    src="https://DEINE-DEPLOY-URL"
    title="Ekliptik Groove — Orbit, Studie, Riff"
    loading="lazy"
    allow="autoplay; fullscreen"
    style="width:100%;height:1000px;border:0;border-radius:16px;background:#0b0e14;"
  ></iframe>
</section>

<style>
  .ekliptik-groove iframe { display:block; }
  @media (max-width: 700px) {
    .ekliptik-groove iframe { height: 1250px; }
  }
</style>
```
