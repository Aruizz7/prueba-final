peliculas = {
    'P101': ['Luz de Otoño', 'drama', 110, 'B', 'Español', False],
    'P102': ['Noche Neón', 'acción', 125, 'C', 'Ingles', True],
    'P103': ['Planeta Agua', 'documental', 90, 'A', 'Español', False],
    'P104': ['Risa Total', 'comedia', 105, 'A', 'Español', True],
    'P105': ['Código Zero', 'thriller', 118, 'C', 'Ingles', True],
    'P106': ['Viajo Lunar', 'ciencia ficción', 132, 'B', 'Ingles', False]
}

cartelera = {
    'P101': [5990, 40],
    'P102': [7990, 0],
    'P103': [4990, 25],
    'P104': [6990, 12],
    'P105': [8990, 8],
    'P106': [7490, 3]
}


def validar_codigo_input(codigo):
    """Valida que el código no esté vacío y que no exista ya."""
    if len(codigo.strip()) == 0:
        print("Error: El código no puede estar vacío.")
        return False
    if codigo.upper() in peliculas:
        print("Error: El código ya existe en el sistema.")
        return False
    return True


def validar_texto(texto, campo):
    if len(texto.strip()) == 0:
        print(f"Error: El campo '{campo}' no puede estar vacío.")
        return False
    return True


def validar_entero_positivo(valor, campo):
    try:
        num = int(valor)
        if num > 0:
            return True
        print(f"Error: El campo '{campo}' debe ser mayor a cero.")
    except ValueError:
        print(f"Error: El campo '{campo}' debe ser un número entero.")
    return False


def validar_clasificacion(clasificacion):
    if clasificacion.upper() in ['A', 'B', 'C']:
        return True
    print("Error: La clasificación debe ser 'A', 'B' o 'C'.")
    return False


def buscar_codigo(codigo):
    """Busca si el código existe (no distingue mayúsculas/minúsculas)"""
    return codigo.upper() in peliculas




def cupos_genero(genero_buscado):
    total = 0
    encontrado = False
    gen_norm = genero_buscado.strip().lower()
    
    for cod, datos in peliculas.items():
        if datos[1].lower() == gen_norm:
            total += cartelera[cod][1]
            encontrado = True
    
    if encontrado:
        print(f"--- Reporte de Género: {genero_buscado.capitalize()} ---")
        print(f"El total de cupos disponibles es: {total}")
    else:
        print("Resultado: No se encontraron películas registradas para ese género.")


def busqueda_precio(p_min, p_max):
    lista_resultados = []
    for cod, info_c in cartelera.items():
        precio = info_c[0]
        cupos = info_c[1]
        if p_min <= precio <= p_max and cupos > 0:
            titulo = peliculas[cod][0]
            lista_resultados.append(f"{titulo}--{cod}")
    
    if not lista_resultados:
        print("Resultado: No hay películas disponibles en ese rango de precios.")
    else:
        lista_resultados.sort()
        print("--- Películas encontradas ---")
        for p in lista_resultados:
            print(f"- {p}")


def actualizar_precio_logic(codigo, nuevo_precio):
    cod = codigo.upper()
    if buscar_codigo(cod):
        cartelera[cod][0] = nuevo_precio
        return True
    return False


def agregar_pelicula_completo(cod, tit, gen, dur, cla, idi, es3d, pre, cup):
    peliculas[cod.upper()] = [tit, gen, dur, cla.upper(), idi, es3d]
    cartelera[cod.upper()] = [pre, cup]


def eliminar_pelicula_logic(codigo):
    cod = codigo.upper()
    if buscar_codigo(cod):
        del peliculas[cod]
        del cartelera[cod]
        return True
    return False


def mostrar_menu():
    print("\n========================================")
    print(" SISTEMA DE GESTIÓN CINEMAX ")
    print("========================================")
    print("1. Consultar cupos totales por género")
    print("2. Buscar películas por rango de precio")
    print("3. Actualizar precio de entrada")
    print("4. Agregar nueva película a cartelera")
    print("5. Eliminar película existente")
    print("6. Salir del sistema")
    print("========================================")


def ejecutar_opcion_1():
    gen = input("Ingrese género a consultar: ")
    cupos_genero(gen)


def ejecutar_opcion_2():
    try:
        p_min = int(input("Ingrese precio mínimo: "))
        p_max = int(input("Ingrese precio máximo: "))
        if p_min > p_max:
            print("Error: El mínimo no puede ser mayor al máximo.")
        else:
            busqueda_precio(p_min, p_max)
    except ValueError:
        print("Error: Ingrese solo números enteros para los precios.")


def ejecutar_opcion_3():
    cod = input("Ingrese código de la película: ")
    if buscar_codigo(cod):
        try:
            nuevo = int(input("Ingrese nuevo precio: "))
            if nuevo > 0:
                actualizar_precio_logic(cod, nuevo)
                print("Éxito: Precio actualizado correctamente.")
            else:
                print("Error: El precio debe ser mayor a cero.")
        except ValueError:
            print("Error: Precio inválido.")
    else:
        print("Error: El código ingresado no existe.")


def ejecutar_opcion_4():
    print("--- Proceso de Alta de Película ---")
    cod = input("Código: ")
    if not validar_codigo_input(cod):
        return
    
    tit = input("Título: ")
    if not validar_texto(tit, "Título"):
        return
    
    gen = input("Género: ")
    if not validar_texto(gen, "Género"):
        return
    
    dur = input("Duración (minutos): ")
    if not validar_entero_positivo(dur, "Duración"):
        return
    
    cla = input("Clasificación (A/B/C): ")
    if not validar_clasificacion(cla):
        return
    
    idi = input("Idioma: ")
    if not validar_texto(idi, "Idioma"):
        return
    
    es3d_in = input("¿Es formato 3D? (s/n): ").lower()
    es3d = (es3d_in == 's')
    
    pre = input("Precio: ")
    if not validar_entero_positivo(pre, "Precio"):
        return
    
    cup = input("Cupos disponibles: ")
    try:
        cup_int = int(cup)
        if cup_int < 0:
            print("Error: Los cupos no pueden ser negativos.")
            return
    except:
        print("Error: Cupos debe ser un número entero.")
        return
        
    agregar_pelicula_completo(cod, tit, gen, int(dur), cla, idi, es3d, int(pre), cup_int)
    print("Éxito: Película registrada exitosamente en el sistema.")


def ejecutar_opcion_5():
    cod = input("Ingrese código de la película a eliminar: ")
    if eliminar_pelicula_logic(cod):
        print("Éxito: Película eliminada correctamente.")
    else:
        print("Error: El código no existe en el sistema.")


def ejecutar_opcion_6():
    print("Saliendo del sistema CineMax. ¡Hasta pronto!")

def aplicar_menu():
    while True:
        mostrar_menu()
        try:
            opcion = int(input("Seleccione una opción (1-6): "))
            if opcion == 1:
                ejecutar_opcion_1()
            elif opcion == 2:
                ejecutar_opcion_2()
            elif opcion == 3:
                ejecutar_opcion_3()
            elif opcion == 4:
                ejecutar_opcion_4()
            elif opcion == 5:
                ejecutar_opcion_5()
            elif opcion == 6:
                ejecutar_opcion_6()
                break
            else:
                print("Opción fuera de rango. Intente de nuevo.")
        except ValueError:
            print("Entrada no válida. Por favor, ingrese un número del 1 al 6.")



def inicializar_sistema():
    print("Cargando sistema CineMax...")

def verificar_integridad():
    """Verifica que los diccionarios estén sincronizados"""
    for k in list(peliculas.keys()):
        if k not in cartelera:
            return False
    return True

def mostrar_creditos():
    print("\nPrograma realizado para la evaluación transversal.")
    print("Espero que cumpla con todos los requerimientos :)")


if __name__ == "__main__":
    inicializar_sistema()
    aplicar_menu()
    mostrar_creditos()
