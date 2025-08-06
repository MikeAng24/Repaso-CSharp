Pregunta 1:

Int fecha;
String nombre;
Float edad = 1f;


Pregunta 2:

Console.WriteLine(Ingresar  Nombre:");
nombre = Console.ReadLine();

Console.WriteLine("Ingresar Fecha de nacimiento:");
fecha = int.Parse(Console.ReadLine());

Console.WriteLine("Ingresar tu edad (edad.meses)");
edad = float.Parse(Console.ReadLine()); 


Pregunta 3:

if(2000<fecha<2025){
	Console.WriteLine("Naciste antes del segundo milenio.");
}

if(fecha >2025){
	Console.WriteLine(“Aún no has nacido”);
}

if(2018<fecha<2022){
	Console.WriteLine(“Naciste en pandemia”);
}

else if(fecha <2000){
	Console.WriteLine(“Naciste en el primer milenio.”);
}

Pregunta 4:

using System;

class Program
{
    static void Main()
    {
        Console.WriteLine("Ingresa tu edad:");
        int edad = int.Parse(Console.ReadLine());
        int contador = 0;

        for (int i = 0; i <= edad; i += 5)
        {
            if (i > 0) 
            {
                Console.WriteLine(contador + " lustro" + (contador != 1 ? "s" : ""));
            }
            contador++;
        }
    }
}


Ejercicio 5:

    // Variables
    string contraseñaSecreta = "1234";
    string contraseña;
    int intentos = 0;
    bool contraseñaDescubierta = false;

    // Bucle do-while (REPETIR-MIENTRAS)
    do {
        print("Ingresa la contraseña (Intento " + (intentos + 1) + "):");
        contraseña = leer();
        
        if (contraseña == contraseñaSecreta) {
            contraseñaDescubierta = true;
            print("¡Contraseña correcta! Acceso concedido.");
        } else {
            print("Contraseña incorrecta");
            intentos++;
        }
    } while (contraseñaDescubierta == false && intentos < 3);

    if (contraseñaDescubierta == false) {
        print("Has agotado tus 3 intentos. Acceso denegado.");
    }
FIN

Ejercicio 6:

INICIO
    // Configuración
    string contraseñaCorrecta = "1234";
    int intentosRestantes = 3;
    bool accesoOtorgado = false;

    // Bucle de intentos
    while (intentosRestantes > 0 && !accesoOtorgado) {
        // Solicitar contraseña
        print("Ingrese la contraseña (" + intentosRestantes + " intentos restantes):");
        string intento = leer();

        // Validación
        if (intento == contraseñaCorrecta) {
            accesoOtorgado = true;
            print("Contraseña correcta.");
        }
        else {
            intentosRestantes--;
            if (intentosRestantes > 0) {
                print("Contraseña incorrecta.");
            }
        }
    }
FIN
