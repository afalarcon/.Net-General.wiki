Welcome to the .Net-General wiki!

* Convertir Hora a militar

        DateTime convertTime = DateTime.ParseExact(s,"hh:mm:sstt",null);

        string convert = convertTime.ToString("HH:mm:ss");
