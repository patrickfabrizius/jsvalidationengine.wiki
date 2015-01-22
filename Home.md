## JsValidationEngine

### Syfte 
Syftet med projektet är att göra ett bra formulär med validering som görs med hjälp av egna meddelanden som ska kunna ha bakåtkompabilitet, språkändringar och mobilanpassning. 

### Kravspec 
* I formuläret kommer HTML5 att användas. Ett problem som uppstår med HTML5 är att många av attributen inte är bakåtkompatibla. Det finns dock flera sätt att lösa detta på, bland annat polyfills, eller att skriva egen bakåtkompabilitet i Javascript eller jQuery. Det går också att använda plugins för jQuery.
* Valideringen till formuläret ska skrivas både på klientsidan och på serversidan, för att göra det säkrare, här bör man använda regular expressions som talar om för användaren på klientisidan vilka tecken som kan skrivas i meddelanderutan. På serversidan används liknande sätt för att säkerställa att inget skadligt kan skrivas i meddelanderutan. Med hjälp av attribut, min och max, som skrivs på klientsidan med jQuery eller i HTML5 kan vi se till att användaren inte skriver för långa meddelanden. 
* Formuläret ska också kunna använda olika språk. Detta ska göras på serversidan för att slippa onödigt jobb om man i framtiden vill ändra i valideringen.
* Formuläret ska också ha responsiv design för att kunna anpassas efter skärmstorlek. Ett exempel på detta är mobile first, som görs med hjälp av HTML och här är HTML5 ett mycket bra alternativ. Man bör också tänka på media queries, css och dylikt. 

### Log 
* Skapat ett formulär i HTML5, lagt till passande attribut för formuläret där det för tillfället finns meddelanderutor till användarnamn, fullständigt namn, lösenord, email, år, datum, veckor och tid. Detta för att testa bakåtkompabilitet med exempelvis datum, email och andra attribut som används i HTML5 som inte fungerar korrekt i alla webbläsare.
* Använder Bootstrap på HTML5 för att få en bra design på formuläret och som inkluderar responsiv design med hjälp av den css som ingår.
* Valideringen skapas just nu med hjälp av jQuery validator plugin för att enkelt kunna skapa meddelanden. Det fungerar utmärkt tillsammans med Javascript, HTML5 och mycket annat och innehåller även plugin för språk och bakåtkompabilitet, dessa ska dock inte användas på grund av andra önskemål som exempelvis att språket inte bör vara på klientsidan. 
Pluginet är enkelt att använda och med hjälp av det skriver man egna regler för varje attribut och tillsätter sedan ett error-meddelande. Valet här blev att lägga in de flesta attribut i jQuery och strunta i att ha dem i HTML för att få allt samlat på ett ställe. Regular expressions är ett exempel, och är till för att kontrollera att användaren inte skriver in felaktig data. Detta måste dock skrivas i en egen metod som sedan tillämpas till reglerna. Required är en annan regel som talar om att det är ett krav att fylla i meddelanderutan. Vi har också valt att använda min och max, som endast används till siffror, för att se till att användaren inte skriver för höga eller för låga tal. Minlength och maxlength påminnner om min och max men används istället till bokstäver och har samma syfte. Till sist sattes så kallade types, som används för att tala om att denna meddelanderuta är till för email eller datum. Denna type kan sättas till true vilket betyder att om användaren inte fyller i korrekt enligt type så är det inte giltigt.
Ett problem med valideringen och HTML-attributen är att de inte är bakåtkompatibla. Bland annat så är inte attributet type det, inte heller attribut som color, url m.m. detta kan dock lösas på flera olika sätt.
* Webshim är ett så kallat polyfill som används tillsammans med HTML5, Javascript och jQuery för bakåtkompabilitet. Detta kommer att testas på formuläret för att "fylla igen" hål, attribut som inte fungerar i äldre webbläsare. Webshim ska enligt källor, bland annat dem själva, inte tynga ner applikationer vilket kan ses som en fördel. 
* Mer kommer...

### Tankar kring projektet
Tankar som dykt upp under tidens gång är hur mycket som krävs för att få allt att fungera korrekt tillsammans. Det är mycket jobb bara för att komma fram till vad som är bäst att använda för varje del. 
Frågor som dykt upp är bland annat vilka attribut som fungerar och vilka gör det inte i alla webbläsare, hur ska man lösa detta problemet? Vilket sätt är det bästa sättet att skriva validering på för att sedan kunna få bra språkmöjligheter? Här fann jag en bra lösning med jQuery Validator plugin som bör fungera enligt flera källor online, och som också är mycket enkel att förstå, ändra i, lägga till o.s.v. 
Jag tittade också mycket på vilka attribut som kan användas och hur HTML5 används på bästa sätt. Regular expressions är ett sätt som jag tidigare inte arbetat så mycket med och som är ett mycket praktiskt sätt att tala om för användaren vilka regler som gäller i meddelanderutan, vilka tecken som kan och inte kan användas. Något liknande bör ju självklart användas på serversidan i efterhand. Där är whitelists och blacklists något som är av vikt för säkerhetsskäl, för att undgå skadlig data. Detta är dock något som man får lösa senare.
Vad som kan tänkas på är om Webshim är ett bra sätt att få bakåtkompabilitet, om inte är antagligen det bästa sättet att lösa det manuellt med Javascript eller dylikt. Det är inte helt säkert att det fungerar med den valideringen som redan finns. 







