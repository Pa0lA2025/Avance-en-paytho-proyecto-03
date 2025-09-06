# Sistema de Gestión de Notas

# Lista para almacenar estudiantes y sus notas
estudiantes = []

# Función para agregar un estudiante
def agregar_estudiante(nombre, nota):
    estudiantes.append({"nombre": nombre, "nota": nota})
    print(f"Estudiante {nombre} agregado con nota {nota}.")

# Función para buscar un estudiante (búsqueda lineal)
def buscar_estudiante(nombre):
    for estudiante in estudiantes:
        if estudiante["nombre"].lower() == nombre.lower():
            return estudiante
    return None

# Función para actualizar la nota de un estudiante
def actualizar_nota(nombre, nueva_nota):
    estudiante = buscar_estudiante(nombre)
    if estudiante:
        estudiante["nota"] = nueva_nota
        print(f"Nota de {nombre} actualizada a {nueva_nota}.")
    else:
        print(f"Estudiante {nombre} no encontrado.")

# Función para mostrar el promedio de las notas
def calcular_promedio():
    if estudiantes:
        total_notas = sum(estudiante["nota"] for estudiante in estudiantes)
        promedio = total_notas / len(estudiantes)
        print(f"El promedio de las notas es: {promedio:.2f}")
    else:
        print("No hay estudiantes registrados.")

# Función para mostrar todos los estudiantes
def mostrar_estudiantes():
    if estudiantes:
        print("\nLista de estudiantes:")
        for estudiante in estudiantes:
            print(f"- {estudiante['nombre']}: {estudiante['nota']}")
    else:
        print("No hay estudiantes registrados.")

# Menú principal
def menu():
    while True:
        print("\n--- Sistema de Gestión de Notas ---")
        print("1. Agregar estudiante")
        print("2. Buscar estudiante")
        print("3. Actualizar nota")
        print("4. Mostrar promedio de notas")
        print("5. Mostrar todos los estudiantes")
        print("6. Salir")
        
        opcion = input("Seleccione una opción: ")
        
        if opcion == "1":
            nombre = input("Ingrese el nombre del estudiante: ")
            try:
                nota = float(input("Ingrese la nota del estudiante: "))
                if 0 <= nota <= 100:
                    agregar_estudiante(nombre, nota)
                else:
                    print("La nota debe estar entre 0 y 100.")
            except ValueError:
                print("Por favor, ingrese un valor numérico válido.")
        
        elif opcion == "2":
            nombre = input("Ingrese el nombre del estudiante a buscar: ")
            estudiante = buscar_estudiante(nombre)
            if estudiante:
                print(f"Estudiante encontrado: {estudiante['nombre']} - Nota: {estudiante['nota']}")
            else:
                print("Estudiante no encontrado.")
        
        elif opcion == "3":
            nombre = input("Ingrese el nombre del estudiante a actualizar: ")
            try:
                nueva_nota = float(input("Ingrese la nueva nota: "))
                if 0 <= nueva_nota <= 100:
                    actualizar_nota(nombre, nueva_nota)
                else:
                    print("La nota debe estar entre 0 y 100.")
            except ValueError:
                print("Por favor, ingrese un valor numérico válido.")
        
        elif opcion == "4":
            calcular_promedio()
        
        elif opcion == "5":
            mostrar_estudiantes()
        
        elif opcion == "6":
            print("Saliendo del sistema. ¡Hasta luego!")
            break
        
        else:
            print("Opción no válida. Intente de nuevo.")

# Ejecutar el programa
menu()
