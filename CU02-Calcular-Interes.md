# Calcular interes del credito

|Campo|Información|
|--|--|
|Autor|@Nicolas Gomez 29/02/2024|
|Nombre|Calcular Interes|
|Descripción|El sistema calcula el valor del interés basado en el tipo de crédito solicitado, con los datos proporcionados por el cliente en el formulario de radicación de crédito, así calculando el valor de cada cuota mensual en el numero de cuotas solicitados|
|Datos entrada|Monto, tipo de credito, numero de cuotas|
|Datos salida|Valor cuota, tasa interes|
|Actor|Funcionario|
|Requerimiento base|CU01|
|Precondiciones|Que haya un valor, un tipo de crédito y un numero de cuotas en la radicacion de credito |
|Postcondiciones|Se añade el valor de las cuotas a la radicación de crédito diligenciado por el usuario para continuar con el proceso|
|Mockup|N/A|

# Flujo
|Actor | Sistema|
|-- | --|
|1. El cliente termina de radicar el formulario de crédito(CU01) |  |
|| 2. Se divide el monto en el numero de cuotas proporcionado|
|| 3. Se añade el interés a cada una de las cuotas dependiendo del tipo de crédito|
|| 4. se envía los valores de las cuotas a el cliente para que continúe el proceso de solicitud de credito(CU01)|

