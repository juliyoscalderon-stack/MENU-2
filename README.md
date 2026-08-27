# MENU-2

```java
import java.util.Scanner;

public class Main {

    // Arreglos para almacenar los datos de los empleados
    public static String[] nombre = new String[100];
    public static float[] sueldo = new float[100];
    public static String[] cargo = new String[100];

    // Cantidad de empleados registrados
    public static int contador = 0;


    // Método principal
    public static void main(String[] args) {

        Scanner entrada = new Scanner(System.in);

        // Llamamos al menú principal
        menu(entrada);

        entrada.close();
    }


    // Menú principal del programa
    public static void menu(Scanner entrada) {

        int opcion;

        do {

            System.out.println("\n==============================");
            System.out.println("       MENU DE EMPLEADOS");
            System.out.println("==============================");
            System.out.println("1. Agregar empleado");
            System.out.println("2. Mostrar empleados");
            System.out.println("3. Buscar empleado");
            System.out.println("4. Editar empleado");
            System.out.println("5. Eliminar empleado");
            System.out.println("6. Salir");
            System.out.println("==============================");
            System.out.print("Seleccione una opcion: ");

            opcion = entrada.nextInt();
            entrada.nextLine();

            // Ejecuta la función según la opción seleccionada
            switch (opcion) {

                case 1:
                    agregarEmpleado(entrada);
                    break;

                case 2:
                    mostrarEmpleados();
                    break;

                case 3:
                    buscarEmpleado(entrada);
                    break;

                case 4:
                    editarEmpleado(entrada);
                    break;

                case 5:
                    eliminarEmpleado(entrada);
                    break;

                case 6:
                    System.out.println("\nPrograma finalizado.");
                    break;

                default:
                    System.out.println("\nOpcion no valida.");
            }

        } while (opcion != 6);
    }


    // Agregar un nuevo empleado
    public static void agregarEmpleado(Scanner entrada) {

        // Verifica que no se superen los 100 empleados
        if (contador >= 100) {
            System.out.println("\nSe alcanzo el limite de 100 empleados.");
            return;
        }

        System.out.println("\n--- AGREGAR EMPLEADO ---");

        System.out.print("Escriba el nombre: ");
        nombre[contador] = entrada.nextLine();

        System.out.print("Escriba el cargo: ");
        cargo[contador] = entrada.nextLine();

        System.out.print("Escriba el sueldo: ");
        sueldo[contador] = entrada.nextFloat();
        entrada.nextLine();

        contador++;

        System.out.println("\nEmpleado agregado correctamente.");
    }


    // Mostrar todos los empleados registrados
    public static void mostrarEmpleados() {

        if (contador == 0) {
            System.out.println("\nNo hay empleados registrados.");
            return;
        }

        System.out.println("\n=== LISTA DE EMPLEADOS ===");

        for (int i = 0; i < contador; i++) {

            System.out.println("\nEmpleado #" + (i + 1));
            System.out.println("--------------------------");
            System.out.println("Nombre: " + nombre[i]);
            System.out.println("Cargo: " + cargo[i]);
            System.out.println("Sueldo: $" + sueldo[i]);
        }
    }


    // Buscar un empleado por su nombre
    public static void buscarEmpleado(Scanner entrada) {

        if (contador == 0) {
            System.out.println("\nNo hay empleados registrados.");
            return;
        }

        System.out.print("\nDigite el nombre del empleado que desea buscar: ");
        String nombreBuscar = entrada.nextLine();

        boolean encontrado = false;

        for (int i = 0; i < contador; i++) {

            if (nombre[i].equalsIgnoreCase(nombreBuscar)) {

                System.out.println("\n=== EMPLEADO ENCONTRADO ===");
                System.out.println("Nombre: " + nombre[i]);
                System.out.println("Cargo: " + cargo[i]);
                System.out.println("Sueldo: $" + sueldo[i]);

                encontrado = true;
            }
        }

        if (!encontrado) {
            System.out.println("\nNo se encontro ningun empleado con ese nombre.");
        }
    }


    // Editar los datos de un empleado
    public static void editarEmpleado(Scanner entrada) {

        if (contador == 0) {
            System.out.println("\nNo hay empleados registrados.");
            return;
        }

        mostrarEmpleados();

        System.out.print("\nDigite el numero del empleado que desea editar: ");
        int posicion = entrada.nextInt();
        entrada.nextLine();

        if (posicion < 1 || posicion > contador) {
            System.out.println("\nEmpleado no encontrado.");
            return;
        }

        // Se convierte la posición del usuario al índice del arreglo
        int indice = posicion - 1;

        System.out.println("\n--- EDITAR EMPLEADO ---");

        System.out.print("Nuevo nombre: ");
        nombre[indice] = entrada.nextLine();

        System.out.print("Nuevo cargo: ");
        cargo[indice] = entrada.nextLine();

        System.out.print("Nuevo sueldo: ");
        sueldo[indice] = entrada.nextFloat();
        entrada.nextLine();

        System.out.println("\nEmpleado editado correctamente.");
    }


    // Eliminar un empleado
    public static void eliminarEmpleado(Scanner entrada) {

        if (contador == 0) {
            System.out.println("\nNo hay empleados registrados.");
            return;
        }

        mostrarEmpleados();

        System.out.print("\nDigite el numero del empleado que desea eliminar: ");
        int posicion = entrada.nextInt();
        entrada.nextLine();

        if (posicion < 1 || posicion > contador) {
            System.out.println("\nEmpleado no encontrado.");
            return;
        }

        int indice = posicion - 1;

        // Desplaza los empleados para ocupar el espacio eliminado
        for (int i = indice; i < contador - 1; i++) {

            nombre[i] = nombre[i + 1];
            cargo[i] = cargo[i + 1];
            sueldo[i] = sueldo[i + 1];
        }

        // Limpia la última posición
        nombre[contador - 1] = null;
        cargo[contador - 1] = null;
        sueldo[contador - 1] = 0;

        contador--;

        System.out.println("\nEmpleado eliminado correctamente.");
    }
}
```
