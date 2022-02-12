# Sustentación 

1. Asi se veria en lenguaje de alto nivel, en este caso con c#.

static void Main(string[] args)

 {
     int posicionInicial = 16384;

     int posicionActual = 0;

     int posicionMaxima = 24575;

     int valorMemoriaActual = 0;

     int input = int.Parse(Console.ReadLine());

        while (input > 0)
        {
            posicionActual = posicionInicial;
            int teclaPresionada = input - 70;

               if(teclaPresionada == 0)
               {
                   while(posicionActual <= posicionMaxima)
                   {
                        valorMemoriaActual = -1;
                        posicionActual++;
                   }
               }
         }

         int input2 = int.Parse(Console.ReadLine());

         while (input2 > 0)
         {
             posicionActual = posicionInicial;
             int teclaPresionada = input2 - 67;

                if (teclaPresionada == 0)
                {
                    while (posicionActual <= posicionMaxima)
                    {
                        valorMemoriaActual = 0;
                        posicionActual++;
                    }
                }
            }

  }

2. Cada instrucción de alto a nivel corresponde a las siguientes instrucciones de bajo nivel.

![Imagen de explicación ](https://upbeduco-my.sharepoint.com/:i:/g/personal/valentina_francoa_upb_edu_co/EQlZr1rg_7tFsr8rV04Q9dgBk5DhGlbJxD3smNaP-s8OPw?e=eM1I9A)