# 🚀 VisionGet Academy Financy - Tu gradio Space

Tu nuevo espacio ha sido creado, sigue estos pasos para comenzar:

## Comience clonando este repositorio usando:

```bash
git clone <URL de tu repositorio>
```

## Crea tu archivo Gradio `app.py` :

```python
import gradio as gr

def greet(name):
    return "Hello " + name + "!!"

demo = gr.Interface(fn=greet, inputs="text", outputs="text")
demo.launch()
```

## Luego confirma y envía:

```bash
git add app.py
git commit -m "Add application file"
git push
```

## Dependencias

Puedes agregar un archivo `requirements.txt` en la raíz del repositorio para especificar las dependencias de Python.

## Personaliza tu espacio

Haz que tu espacio se destaque personalizando tus emojis, colores y descripción editando los metadatos en tu archivo `README.md`.

## Documentación

Lee la documentación completa de Gradio Spaces [aquí](https://www.gradio.app/guides/creating-a-gradio-space).
