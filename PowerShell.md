# PowerShell

Recopilació d'exercicis i links amb informació sobre powerShell

## Exercici 1:  juntar fitxer de text en 1

Per  juntar fitxers de text (per exemple, 100 fitxers de text, cada un  amb una sentència sql)  en un sol fitxer que les tingui totes, es pot executar una sentència PowerShell que ho faci.

Cal obrir una finestra powerShell de windows i en una carpeta on tinguem tots els fitxers a juntar, executem la següent sentència:

```
for %f in (*.sql) do type "%f" >> tots.sql 
```

**Pasos a seguir per l'exemple**:

1.- Tenemos 100 fitxers amb sentències sql que volem executar de cop:

1.- Es posen tots els fitxers en una carpeta

2.- S'obre una finestra PowerShell en aquesta carpeta (amb MAYÚS +  CLIC-D obtenim menú contextual amb l'opció obrir finestra PowerShell

![](https://user-images.githubusercontent.com/70383718/132464788-414c6462-c98a-4b76-8a12-717ce9c67582.png)

3.- Executem cmd dins de la finestra PowerShell

4.- Executem la sentencia **for %f in (\*.sql) do type "%f" >> todos.sql**

**y ja tenim el fitxer tots.sql amb les 100 sentèncias.**

## Exercici 2: Escriure en un fitxer excel desde PowerShell

Mirar el següent blog i seguir les instruccions

**font:**

[https://blog.victorsilva.com.uy/excel-desde-powershell/](https://blog.victorsilva.com.uy/excel-desde-powershell/)

## Exercici 3: Modificar tot un conjunt de fitxers de forma automàtica

Mirar el següent post i fer un canvi a un conjunt de fitxers situats a una carpeta

Font:

[https://www.it-swarm-es.com/es/powershell/recorrer-los-archivos-en-un-directorio-usando-powershell/1042044101/](https://www.it-swarm-es.com/es/powershell/recorrer-los-archivos-en-un-directorio-usando-powershell/1042044101/)

## Exercici 4: Mirar la documentació de microsoft sobre powershell

[https://docs.microsoft.com/es-es/powershell/scripting/how-to-use-docs?view=powershell-7.2](https://docs.microsoft.com/es-es/powershell/scripting/how-to-use-docs?view=powershell-7.2)

## Exercici 5: fer un recorregut per cada carpeta d'un director i mirar l'espai que ocupa

Per això fem servir foreach i $file

```
foreach ($file in Get-ChildItem)
{
    Write-Host $file
    Write-Host $file.length
    Write-Host $file.lastaccesstime
}
```