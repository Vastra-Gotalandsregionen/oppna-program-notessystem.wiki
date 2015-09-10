


# Introduktion 

Notessystem ?r ansats till att samla portletar som integrerar mot Lotus Notes under ett "tak".

I dagsl?get finns det en portlet som integrerar mot notes via en REST-full webservice som konsoliderar infromation fr?n b?de Noteskalendern och Regionkalendern. I portleten visas de kommande sju dagarnas aktiviteter fr?n dessa kalendrar. Det finns ?ven m?jlighet att hoppa fram och tillbaka i tiden f?r att se framtida h?ndelser och historik.


# Teknik 

Portleten ?r utformad enligt [JSR 286](http://jcp.org/en/jsr/detail?id=286 ) med hj?lp av Spring Portlet MVC. Integrationen mot notes sker via en RESTfull webservice som anropas mha Springs [RestTemplate](http://static.springsource.org/spring/docs/3.0.x/javadoc-api/org/springframework/web/client/RestTemplate.html ).

Konvertering fr?n xml till java objekt (aka. unmarshalling eller deserialization) g?rs mha [JAXB](http://java.sun.com/developer/technicalArticles/WebServices/jaxb/ ).

Information om vart webservicen f?rv?ntas ligga hittas f.n. i security.properties som inte ?r incheckad i svn utan m?ste l?ggas in manuellt innan systemt byggs. Exempel p? hur filen skall se ut hittas [security.properties.template](https://github.com/Vastra-Gotalandsregionen//oppna-program-notessystem/source/browse/trunk/calendar/modules/portlet/src/main/resources/security.properties.template ).