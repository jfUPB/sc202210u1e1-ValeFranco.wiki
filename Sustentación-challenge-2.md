# Sustentación 

Asi se veria en lenguaje de alto nivel, en este caso con c#.

static void Main(string[] args)

 {
     int contadorInicial = 16384;

     int contadorActual = 0;

     int posicionMaxima = 24575;

     int valorMemoria = 0;

     int input = int.Parse(Console.ReadLine());

        while (input > 0)
        {
            contadorActual = contadorInicial;
            int teclaPresionada = input - 70;

               if(teclaPresionada == 0)
               {
                   while(contadorActual <= posicionMaxima)
                   {
                        valorMemoria = -1;
                        contadorActual++;
                   }
               }
         }

         while (input > 0)
         {
             contadorActual = contadorInicial;
             int teclaPresionada = input - 67;

                if (teclaPresionada == 0)
                {
                    while (contadorActual <= posicionMaxima)
                    {
                        valorMemoria = 0;
                        contadorActual++;
                    }
                }
            }

  }