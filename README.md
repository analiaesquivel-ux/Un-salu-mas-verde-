# Un-Salu-Más-Verde-
Un proyecto para solucionar la problemática ambiental de nuestro pueblo.
import json
import os

ARCHIVO = "san_luis_verde.json"

# Puestos verdes de San Luis del Palmar
# Las ubicaciones son ejemplos que deben verificarse
puestos = [
    {
        "nombre": "Puesto Verde 1",
        "calle": "Misiones",
        "referencia": "Zona de calle Misiones",
        "residuos": ["plastico", "papel", "carton"]
    },
    {
        "nombre": "Puesto Verde 2",
        "calle": "Rio Gavia",
        "referencia": "Zona de Rio Gavia",
        "residuos": ["plastico", "vidrio", "papel"]
    }
]

propuestas = []

# Informacion sobre reciclaje
reciclaje = {
    "Plastico": "Separar botellas y envases limpios y secos.",
    "Papel": "Depositar diarios, hojas y papeles limpios.",
    "Carton": "Doblar las cajas y mantenerlas secas.",
    "Vidrio": "Separar frascos y botellas con cuidado.",
    "Metal": "Separar latas y envases metalicos limpios."
}


# Guardar la informacion
def guardar_datos():
    datos = {
        "puestos": puestos,
        "propuestas": propuestas
    }

    with open(ARCHIVO, "w", encoding="utf-8") as archivo:
        json.dump(datos, archivo, indent=4, ensure_ascii=False)


# Cargar la informacion guardada
def cargar_datos():
    global puestos, propuestas

    if os.path.exists(ARCHIVO):
        try:
            with open(ARCHIVO, "r", encoding="utf-8") as archivo:
                datos = json.load(archivo)

            puestos = datos.get("puestos", puestos)
            propuestas = datos.get("propuestas", [])

        except (json.JSONDecodeError, OSError):
            print("No se pudieron cargar los datos.")
            propuestas = []


# Mostrar los datos de un puesto
def mostrar_un_puesto(puesto):
    print("\nNombre:", puesto["nombre"])
    print("Calle:", puesto["calle"])
    print("Referencia:", puesto["referencia"])
    print("Recibe:", ", ".join(puesto["residuos"]))


# Mostrar todos los puestos verdes
def mostrar_puestos():
    print("\n--- PUESTOS VERDES DISPONIBLES ---")

    for puesto in puestos:
        mostrar_un_puesto(puesto)


# Buscar puestos por calle
def buscar_puesto():
    calle = input("\nIngrese el nombre de la calle: ").strip().lower()

    if not calle:
        print("\nDebe escribir el nombre de una calle.")
        return

    encontrados = [
        puesto for puesto in puestos
        if calle in puesto["calle"].lower()
    ]

    if encontrados:
        print("\nPuestos verdes encontrados:")

        for puesto in encontrados:
            mostrar_un_puesto(puesto)
    else:
        print("\nNo se encontraron puestos en esa calle.")
        print("Puede proponer la instalacion de uno nuevo.")


# Informacion sobre reciclaje
def informacion_reciclaje():
    print("\n--- COMO RECICLAR ---")

    for material, consejo in reciclaje.items():
        print(f"\n{material}: {consejo}")


# Proponer un nuevo puesto verde
def proponer_puesto():
    print("\n--- PROPONER UN NUEVO PUESTO VERDE ---")

    nombre = input("Ingrese su nombre: ").strip()
    calle = input("Ingrese la calle o zona: ").strip()
    motivo = input("¿Por que considera necesario el puesto?: ").strip()

    if not nombre or not calle or not motivo:
        print("Todos los campos son obligatorios.")
        return

    propuesta = {
        "nombre": nombre,
        "calle": calle,
        "motivo": motivo
    }

    propuestas.append(propuesta)
    guardar_datos()

    print("\n¡Propuesta registrada correctamente!")
    print("La propuesta sera evaluada para una futura instalacion.")


# Mostrar propuestas
def mostrar_propuestas():
    print("\n--- PROPUESTAS REGISTRADAS ---")

    if not propuestas:
        print("No hay propuestas registradas.")
        return

    for numero, propuesta in enumerate(propuestas, start=1):
        print("\nPropuesta:", numero)
        print("Nombre:", propuesta["nombre"])
        print("Calle:", propuesta["calle"])
        print("Motivo:", propuesta["motivo"])


# Menu principal
def menu():
    while True:
        print("\n====================================")
        print("      POR UN SAN LUIS MAS VERDE")
        print("       SAN LUIS DEL PALMAR")
        print("====================================")
        print("1. Ver puestos verdes")
        print("2. Buscar puestos por calle")
        print("3. Informacion sobre reciclaje")
        print("4. Proponer un nuevo puesto verde")
        print("5. Ver propuestas registradas")
        print("6. Salir")
        print("====================================")

        opcion = input("Seleccione una opcion: ").strip()

        if opcion == "1":
            mostrar_puestos()

        elif opcion == "2":
            buscar_puesto()

        elif opcion == "3":
            informacion_reciclaje()

        elif opcion == "4":
            proponer_puesto()

        elif opcion == "5":
            mostrar_propuestas()

        elif opcion == "6":
            print("\nGracias por utilizar nuestro programa.")
            print("¡Por un San Luis mas verde!")
            break

        else:
            print("\nOpcion incorrecta. Intente nuevamente.")


# Inicio del programa
if __name__ == "__main__":
    cargar_datos()
    menu()
