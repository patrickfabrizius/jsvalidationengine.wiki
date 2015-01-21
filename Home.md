## JsValidationEngine

### Syfte 
Syftet med projektet är att göra ett bra formulär med validering som görs med hjälp av egna meddelanden som ska kunna ha bakåtkompabilitet, språkändringar och mobilanpassning. 

### Kravspec 
För detta formuläret används HTML5 och tillhörande attribut. Problemet med HTML5 och dess type attribut är att det inte är bakåtkompatibelt, att använda bland annat email och date fungerar inte i alla webbläsare, och detsamma gäller attribut som color, url, pattern m.m. Detta problemet kan lösas med hjälp av exempelvis så kallade polyfills som används för att "täppa igen" sådana hål. Man kan också helt enkelt låta bli att använda types och istället lösa det med hjälp av kod i Javascript eller jQuery. Vad gäller type attribut som email löses det enkelt med regular expressions där man istället talar om vad som får skrivas in i meddelanderutan. Detta är ett effektivt sätt och kan användas både med hjälp av jQuery och i HTML5. I detta fall med jQuery validator plugin, som valts för att skriva validering. 
jQuery validator plugin fungerar som ett enkelt verktyg att sätta regler och tillhörande meddelanden för varje meddelanderuta där användaren kan skriva in data. Detta plugin fungerar utmärkt till att skriva egna meddelanden och använda HTML5 attribut. Exempel som används är regular expressions, som dock måste skrivas med hjälp av egen metod som sedan appliceras till reglerna. Required är en regel som kan sättas till true om man vill att det ska vara ett krav att fylla i meddelanderutan. Minlength och maxlength används till bokstäver, min och max används till siffror, och slutligen även en slags type metod som används till date och email och som sätts till true. Detta för att tala om att om värdet är giltigt eller inte, och om det är det så returneras true.
För att få formuläret att bli bakåtkompatibelt kommer vi att testa att använda så kallade polyfills som nämns ovan, ett mycket populärt sådant är Webshim. Webshim ska fungera utmärkt tillsammans med både HTML5 och jQuery. 

### Log 

Vecka 51
* Skapa ett formulär i HTML5, lagt till attribut.
* La till Bootstrap på HTML för att få en bra design på formuläret.
* Studerade 

Vecka 2
* 

Vecka 3
* 

Vecka 4
* 

Tankar:
 







