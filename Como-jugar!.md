# 🎮 Guía de juego

Esta guía explica cómo jugar una trivia pregunta a pregunta usando los endpoints de play y answer.

## Levanta la app

```shell
$ docker compose up --build
[+] Building 10.3s (16/16) FINISHED                                                                                       
 => [internal] load local bake definitions    
 ...
api-1  | INFO:     Started server process [8]
api-1  | INFO:     Waiting for application startup.
api-1  | INFO:     Application startup complete.
``` 

## Iniciar una trivia

Reemplaza `<user_id>` y `<trivia_id>` por tus UUID:

```shell
curl -s \
  'http://0.0.0.0:8000/users/<user_id>/trivias/<trivia_id>/play' | jq
```

Respuesta esperada

```json
{
  "message": "Comencemos con la trivia: <trivia_name>. Aquí va tu primera pregunta",
  "question_id": "…",
  "text": "…",
  "options": [
    {
      "option_id": "…",
      "text": "…",
      "answer": "http://0.0.0.0:8000/users/.../trivias/.../questions/.../options/..."
    }
  ]
}
```

## Responder una pregunta

Toma el campo answer de la opción que crear que es la correcta y ejecútalo con POST:

```shell
curl -s -X POST \
  'http://0.0.0.0:8000/users/<user_id>/trivias/<trivia_id>/questions/<question_id>/options/<option_id>' | jq
```

Respuesta esperada

```json
{
  "message": "¡Correcto! Vamos con la siguiente.",
  "finished": false,
  "question_id": "…",
  "text": "…",
  "options": [
    { "option_id": "…", "text": "…", "answer": "http://..." }
  ]
}
```

## Finalizar la trivia

Cuando respondes la última pregunta el endpoint retorna tu puntaje

```json
{
  "message": "Trivia finalizada. Tu puntaje final es 5.",
  "finished": true,
  "score": 5
}
```

### Reanudar una trivia en progreso

Si necesitas retomar el flujo vuelve a llamar a play:

```shell
curl -s \
  'http://0.0.0.0:8000/users/<user_id>/trivias/<trivia_id>/play' | jq
```

La API devolverá la pregunta pendiente actual (si existe) o indicará que la trivia ya finalizó.