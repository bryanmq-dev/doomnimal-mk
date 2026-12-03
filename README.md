# DOOMNIMAL — página de presentación

Sitio estático (un solo `index.html` más `assets/`) pensado para servirse en `doomnimal.bryanmq.com/about`.

## Probar en local

```
python3 -m http.server 8000
```

## Desplegar en /about con nginx

Copia el contenido de este repositorio a una carpeta, por ejemplo `/usr/share/nginx/about`, y añade al `server` del juego:

```nginx
location = /about { return 301 /about/; }
location ^~ /about/ { alias /usr/share/nginx/about/; index index.html; }
```

El `^~` evita que las reglas de archivos `.br` del juego intercepten esta ruta.

Si el servidor entrega `index.html` en `/about` sin barra final, la propia página redirige a `/about/` para que las rutas relativas funcionen.

## Créditos

Castle Kit de Kenney (CC0), «Cat SFX» de Macro en OpenGameArt (CC-BY 3.0), tipografías Pirata One y Oswald (SIL OFL, licencias en `assets/`).
