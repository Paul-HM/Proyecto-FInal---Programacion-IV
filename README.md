# Sistema de facturación para una tienda agrícola

Parcial Final de Programación Orientada a Objetos: herencia y relaciones.
Universidad Tecnológica de Pereira. Docente: Alejandro Rodas Vásquez.

**Pareja:** Paula Andrea Hernández Marin y Miguel Garcia Aguirre

## Qué hace

Modela la facturación de una tienda agrícola que vende productos de control
(control de plagas y fertilizantes) y antibióticos para animales de granja.
Un cliente puede tener muchas facturas, y cada factura está compuesta por
uno o más productos con su cantidad.

No tiene interfaz ni base de datos: es solo el modelo de clases y sus pruebas.

## Estructura

```
modelo/
    tipo_animal.py
    producto.py
    producto_control.py
    control_plagas.py
    control_fertilizantes.py
    antibiotico.py
    cliente.py
    factura.py
    detalle_factura.py
test/
    test_*.py          (una prueba por cada clase del modelo)
diagramas/
    diagrama_clases.puml
    diagrama_componentes.puml
```

Cada clase está en su propio archivo. `modelo` y `test` son paquetes separados,
y `test` depende de `modelo` pero no al revés.

## Jerarquía de clases

```
Producto (abstracta)
├── ProductoControl
│   ├── ControlPlagas
│   └── ControlFertilizantes
└── Antibiotico

Cliente 1 ── 0..* Factura 1 ── 1..* DetalleFactura * ── 1 Producto
```

Algunas decisiones que tomamos:

- `Producto` es una clase base abstracta con nombre y precio, para que una
  factura pueda mezclar productos de distinto tipo sin tratarlos por separado.
- `DetalleFactura` guarda el producto y la cantidad comprada. Sin esta clase
  no se podría comprar más de una unidad del mismo producto.
- `Factura.valor_total` se calcula a partir de los detalles, no se guarda.
- La relación entre `Cliente` y `Factura` es bidireccional: al crear una
  factura, esta se registra sola en el historial del cliente.
- El enunciado menciona antibióticos para bovinos y porcinos pero luego lista
  también caprinos. Incluimos los tres en el enum `TipoAnimal`.
- Todos los atributos son obligatorios. Los constructores lanzan `ValueError`
  si falta alguno o si es inválido (por ejemplo, una dosis fuera de 400 a 600).

## Cómo correr las pruebas

Se necesita Python 3. No hay dependencias externas, solo `unittest`.

Desde la carpeta raíz del proyecto (no desde dentro de `test/`):

```
python -m unittest discover -v
```

## Ejemplo rápido

```python
from datetime import date

from modelo.antibiotico import Antibiotico
from modelo.cliente import Cliente
from modelo.control_plagas import ControlPlagas
from modelo.detalle_factura import DetalleFactura
from modelo.factura import Factura
from modelo.tipo_animal import TipoAnimal

cliente = Cliente("Ana Pérez", "123456")
insecticida = ControlPlagas("ICA-1", "Insecticida", 15, 12000, 5)
antibiotico = Antibiotico("Oxitetraciclina", 500, TipoAnimal.BOVINO, 35000)

factura = Factura(cliente, date(2026, 12, 2), [
    DetalleFactura(insecticida, 2),
    DetalleFactura(antibiotico, 1),
])

print(factura.valor_total)   # 59000
print(cliente.facturas)      # contiene la factura creada
```
