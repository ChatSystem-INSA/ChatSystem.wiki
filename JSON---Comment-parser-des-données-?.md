# Introduction
JSON est un format d'échange de données. JSON : JavaScript Object Notation est issue de Javascript et il est beaucoup utilisé dans le web. Il est néanmoins **indépendant** de tout langage de programmation.

### Exemple de données au format JSON : 
```JSON
{
     place_id: "63229786",
     licence: "Data © OpenStreetMap contributors, ODbL 1.0. http://www.openstreetmap.org/copyright",
     osm_type: "way",
     osm_id: "32599719",
     boundingbox: [
         "43.5655046",
         "43.5738222",
         "1.4642044",
         "1.4712306"
     ],
     lat: "43.56971565",
     lon: "1.46837895214647",
     display_name: "INSA, Avenue de Rangueil, Rangueil, Sauzelong, Pech David, Pouvourville, Toulouse Sud-Est, Toulouse, Haute-Garonne, Midi-Pyrénées, France métropolitaine, 31000;31100;31200;31300;31400;31500, France",
     class: "amenity",
     type: "college",
     importance: 0.321,
     icon: "http://nominatim.openstreetmap.org/images/mapicons/education_school.p.20.png"
}
```

Exemple de données que peut nous renvoyer une API au format JSON. (http://nominatim.openstreetmap.org/search/INSA%20de%20Toulouse?format=json) 

En JSON un `object` est représenté par des accolades `{}`. A l'intérieur on retrouve un ensemble de couple `attribut:valeur`. Les valeurs peuvent être : 
* `string`
* `number`
* `object`
* `array`
* `true`/`false`
* `null`

Chaque couple est séparé par une virgule.

Un `array` est représenté par des crochets `[]`. A l'intérieur on retrouve les valeurs du tableau séparées par des virgules : `[valeur1,valeur2,valeur3]`. Le type des valeurs est le même que précédement. 

L'envoi de données JSON peut commencer par un `object` ou par un `array`.

### JSON ou XML ?
Un des inconvénients du JSON par rapport au XML est qu'il ne met pas en place de vérification des données. En XML on peut s'assurer que l'objet contient bien le bon nombre d'attributs.

Un des avantages est sa lisibilité par rapport au XML : il est plus concis et plus lisible.

Même exemple que précédement au format XML : 
```XML
<searchresults timestamp="Thu, 27 Nov 14 10:37:19 +0000" attribution="Data © OpenStreetMap contributors, ODbL 1.0. http://www.openstreetmap.org/copyright" querystring="INSA de Toulouse" polygon="false" exclude_place_ids="63229786,18125046,41873813,19611110" more_url="http://nominatim.openstreetmap.org/search?format=xml&exclude_place_ids=63229786,18125046,41873813,19611110&accept-language=fr-FR,fr;q=0.8,en-US;q=0.6,en;q=0.4,bg;q=0.2&q=INSA+de+Toulouse">
<place place_id="63229786" osm_type="way" osm_id="32599719" place_rank="30" boundingbox="43.5655046,43.5738222,1.4642044,1.4712306" lat="43.56971565" lon="1.46837895214647" display_name="INSA, Avenue de Rangueil, Rangueil, Sauzelong, Pech David, Pouvourville, Toulouse Sud-Est, Toulouse, Haute-Garonne, Midi-Pyrénées, France métropolitaine, 31000;31100;31200;31300;31400;31500, France" class="amenity" type="college" importance="0.321" icon="http://nominatim.openstreetmap.org/images/mapicons/education_school.p.20.png"/>
</searchresults>
```

# Utilisation de Jackson pour parser nos données
Pour installer Jackson et avoir plus d'informations sur son fonctionnement : https://github.com/FasterXML/jackson-databind/blob/master/README.md#non-maven

Jackson offre 3 façons de parser nos données : 

1. POJOs to JSON : le plus simple. Il va parser un flux JSON en objet métier JAVA et inversement 
2. TreeModel : Jackson va utiliser une approche en forme arbre pour représenter les données JSON. 
3. Streaming parser : le plus performant et utilise le moins de ressource. Utile pour des grandes quantités de données à parser mais plus complexe à mettre en place.

## POJOs to JSON
Aussi simple à mettre en oeuvre que la sérialisation/désérialisation en JAVA : le DataBinding établi un mapping entre une classe JAVA et son object JSON.

### La sérialisation
Exemple : 
```JAVA
class Hello {
    private String username;
    
    // Constructor
    public Hello() {}
    public Hello(String name) { setUsername(name); }

    // Getter and setters
    public String getUsername() { return this.username; }
    public void setUsername(String username) { this.username = username; }
}
```
Si je veux convertir ma classe `Hello` en JSON, j'utilise `com.fasterxml.jackson.databind.ObjectMapper` : 
```JAVA
ObjectMapper mapper = new ObjectMapper();
mapper.writeValue(new File("hello.json"), new Hello("toto");
```
`hello.json` : 
```JSON
{
    username: "toto"
}
```
On peut également sérialiser des `List` : 
```JAVA
ArrayList<Hello> list = new ArrayList<Hello>();
list.add(new Hello("toto"));
list.add(new Hello("tata")):
ObjectMapper mapper = new ObjectMapper();
mapper.writeValue(new File("hellos.json"),list);
```
`hellos.json` : 
```JSON
[ 
    { username: "toto" },
    { username: "tata" },
]
```

### La désérialisation
Si le fichier JSON contient un seul objet de type `Hello` : 
```JAVA
Hello toto = mapper.readValue(new File("hello.json"), Hello.class);
```

Lorsque le fichier contient une liste de valeur de type `Hello` : 

```JAVA
ArrayList<Hello> hellos = mapper.readValue(new File("hello.json"), new TypeReference<ArrayList<Hello>>() {} );
```
`TypeReference` est utilisé pour éviter les problèmes des types génériques. En effet la classe `ArrayList` est de type générique et on doit préciser de quelle type il s'agit.

### SimpleDataBinding
On est pas obligé de créer une classe JAVA spécifique pour parser un flux JSON : utilisation du `SimpleDataBinding`.

Jackson établi une correspondance entre les différents types JSON et JAVA : 

JSON Type            | Java Type
-------------------- | -------------------------------------------------
object               | LinkedHashMap<String,Object>
array                | ArrayList<Object>
string               | String
number (no fraction) | Integer, Long or BigInteger (smallest applicable)
number (fraction)    | Double (configurable to use BigDecimal)
true/false           | Boolean
null                 | null
Source : http://wiki.fasterxml.com/JacksonDataBinding

On peut donc parser `hello.json` : 
```JAVA
LinkedHashMap<String,String> toto = mapper.readValue(new File("hello.json"), new TypeReference<LinkedHashMap<String,String>>() {} );
System.out.println("username:"+toto.get("username")); // Print username:toto
```

## Utiliser des annotations
Les annotations permettent de modifier le comportement par défaut du parser. Par exemple, vous pouvez lui indiquer un attribut à omettre ou un nom d'attribut différent dans le document JSON.
Toutes les annotations documentées ici : https://github.com/FasterXML/jackson-databind/blob/master/README.md#annotations-changing-property-names

# Vers l'utilisation d'une factory
Mettre en place le design pattern factory nous permet de changer facilement le moyen de parser nos messages : on veut pouvoir utiliser XML ou la sérialisation JAVA à la place de JSON par exemple.

Voici un exemple de mise en place d'une factory avec JSON 

### Création de l'abstract factory
```JAVA
public abstract class AbstractFactory {
    public enum Type {JSON};
    
    public abstract HelloParser getHelloParser();
    
    public static AbstractFactory getFactory(Type choice){
         switch(choice) {
             case JSON:
                 return JSONFactory.getInstance();
             default:
                 return null;
    }
}
```
### JSONFactory
```JAVA
public class JSONFactory extends AbstractFactory {
    private static JSONFactory instance = null;
    
    private JSONFactory() {} // Pattern Singleton
    
    public static synchronized JSONFactory getInstance() {
        if(instance == null) instance = new JSONFactory();
        return instance;
    }
  
    public HelloParser getHelloParser() {
        return new HelloParserJSON();
    }
}
```

### HelloParser
```JAVA
public interface HelloParser {
    public Hello read(InputStream data) throws IOException;
    public OutputStream write(Hello data) throws IOException;
}
```

### HelloParserJSON
```JAVA
public class HelloParserJSON implements HelloParser {
    private ObjectMapper mapper = new ObjectMapper();   
 
    @Override
    public Hello read(InputStream data) throws IOException {
        return mapper.readValue(data,Hello.class);
    }
    
    @Override
    public OutputStream write(Hello data) throws IOException {
        OutputStream out = new OutputStream();      
        mapper.write(out, data);
        return out;
    }
}
```

### TestFactory
```JAVA
public class TestFactory {
    public static void main(int argc, String[] argv){
        AbstractFactory factory = AbstractFactory.getFactory(AbstractFactory.JSON); // Change just this line for use XML instead
        HelloParser parser = factory.getHelloParser();
        parser.write(new Hello("toto"));
    } 
}
```

# Ressources utiles
* https://github.com/FasterXML/jackson-databind
* http://wiki.fasterxml.com/JacksonHome
* http://www.studytrails.com/java/json/java-jackson-introduction.jsp
* http://www.json.org/

Remarque sur la [licence d'utilisation de JSON](http://www.json.org/license.html) : `The Software shall be used for Good, not Evil. `