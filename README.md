# Detecção de Objetos com YOLOv5

Script de inferência de imagens com YOLOv5: detecta objetos em todas as imagens `.jpg` de um diretório e salva as imagens com as detecções (bounding boxes e rótulos).

## Pré-requisitos

- Python 3.7+
- PyTorch
- torchvision

Instale as dependências:

```bash
pip install -r requirements.txt
```

## Como usar

1. Coloque as imagens `.jpg` em `yolov5/data/images/`.
2. Execute o script:

```bash
python yolo.py
```

3. Os resultados são impressos no console e as imagens processadas são salvas em `detect/exp`.

## Funcionamento

- **Carregamento do modelo:** YOLOv5 carregado via PyTorch Hub.
- **Inferência:** executada em todas as imagens `.jpg` do diretório.
- **Resultados:** predições impressas no console; imagens salvas em `detect/exp`.

## Autor

[Eduardo Petrocchi](https://github.com/eduardopetrocchi)
