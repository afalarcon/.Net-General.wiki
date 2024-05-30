Welcome to the .Net-General wiki!

* Convertir Hora a militar

        DateTime convertTime = DateTime.ParseExact(s,"hh:mm:sstt",null);

        string convert = convertTime.ToString("HH:mm:ss");



***
Codigo para saber el dia de una fecha entregada


     string fecha = "12-05-2024";
     var separadoSplit = fecha.Split("-");
     
     int dia = int.Parse(separadoSplit[0]);
     int mes = int.Parse(separadoSplit[1]);
     int ano = int.Parse(separadoSplit[2]);
     
     DateTime fechaAjustada = new DateTime(ano,mes,dia);
     var result = string.Empty;
     var day = (int)fechaAjustada.DayOfWeek;
     switch(day)
     {
         case 1:
         result="Lunes";
         break;
         case 2:
         result="Martes";
         break;
         case 3:
         result="Miercoles";
         break;
         case 4:
         result="Jueves";
         break;
         case 5:
         result="Viernes";
         break;
         case 6:
         result="Sabado";
         break;
         case 0:
         result="Domingo";
         break;
     }


##### Model Binding
