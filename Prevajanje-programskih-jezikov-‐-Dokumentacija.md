# Načrtovanje jezika

## S pomočjo BNF notacije opiši semantiko jezika [[DD-111]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-111)

[**BNF notacijo**](https://en.wikipedia.org/wiki/Backus%E2%80%93Naur_form) uporabljamo za opis sintakse formalnega oziroma programskega jezika. Omogoča nam, da preverimo, ali je gramatika **LL(1)** oziroma, da se lahko na podlagi naslednjega **žetona** (token-a) vedno **enolično** odločimo za produkcijo.

BNF gramatike sestavimo tako, da si najprej napišemo nekaj primerov jezika. Potem napišemo prvo različico BNF-ja, ki pa najverjetneje ne bo pravilna. Z revizijami BNF-ja in pozornostjo na robne primere notacijo izpopolnjujemo, dokler ni pravilna.

```groovy
Main_Program ::= Main_Program’’ semicol Main_Program’
Main_Program’ ::= Main_Program semicol Main_Program’
Main_Program’ ::= ''
Main_Program’’ ::= Declaration
Main_Program’’ ::= Assignment
Main_Program’’ ::= City
Main_Program’’ ::= For
Declaration ::= const Declaration’
Declaration ::= Declaration’
Declaration’ ::= Type variable equals Expression
Declaration’ ::= List variable equals ListContent
Assignment ::= hash variable equals Expression
List ::= type_list lthen Type mthan
ListContent ::= lsq_bracket Inner_List rsq_bracket
Inner_List ::= Expression Inner_List’
Inner_List’ ::= comma Expression Inner_List’
Inner_List’ ::= ''
Type ::= type_number
Type ::= type_string
Type ::= type_coordinate
Expression ::= Additive
Additive ::= Multiplicative Additive’
Additive’ ::= plus Multiplicative Additive’
Additive’ ::= minus Multiplicative Additive’
Additive’ ::= ''
Multiplicative ::= Exponential Multiplicative’
Multiplicative’ ::= times Exponential Multiplicative’
Multiplicative’ ::= divide Exponential Multiplicative’
Multiplicative’ ::= integer-divide Exponential Multiplicative’
Multiplicative’ ::= ''
Exponential ::= Unary Exponential’
Exponential’ ::= pow Unary Exponential’
Exponential’ ::= ''
Unary ::= plus Primary
Unary ::= minus Primary
Unary ::= Primary
Primary ::= real
Primary ::= variable
Primary ::= lbracket Additive rbracket
City ::= city variable block_start City’ block_end semicol
City’ ::= City’’’ semicol City’’
City’’ ::= City’ semicol City’’
City’’ ::= ''
City’’’ ::= City_Constructs
City’’’ ::= Declaration
City’’’ ::= Assignment
City’’’ ::= Print
Print ::= print lbracket Expression rbracket
City_Constructs ::= Restaurant
City_Constructs ::= Road
Restaurant ::= Name Shape Marker Routes
Name ::= name colon String
String ::= variable
String ::= string
Shape ::= shape colon block_start Lines block_end
Lines ::= hash Line hash Line hash Line Line’
Line’ ::= hash Line Line’
Line’ ::= ''
Line ::= line lsq_bracket Coord comma Coord rsq_bracket
Coord ::= variable
Coord ::= lbracket Expression comma Expression rbracket
Marker ::= Marker’
Marker ::= ''
Marker’ ::= marker colon Point
Point ::= point lsq_bracket Coord rsq_bracket
Routes ::= Routes’
Routes ::= ''
Routes’ ::= routes colon lsq_bracket Roads rsq_bracket
Roads ::= Road Road’
Road’ ::= comma Road Roads’
Road’ ::= ''
Road ::= road variable block_start Name Road_Shapes block_end
Road_Shapes ::= shape colon block_start  Road_Shapes’ Road_Shapes block_end
Road_Shapes’ ::= Road_Shape semicol Road_Shapes’
Road_Shapes’ ::= ''
Road_Shape ::= Line
Road_Shape ::= Bend
Bend ::= hash bend lsq_bracket Coord comma Coord comma Expression rsq_bracket
For ::= foreach variable in Variable block_start Program block_end
Variable ::= variable
Variable ::= Radius
Radius ::= lsq_bracket Coord comma Expression rsq_bracket
Program ::= Program’’ semicol Program’
Program’ ::= Program semicol Program’
Program’ ::= ''
Program’’ ::= Declaration
Program’’ ::= Assignment
Program’’ ::= Print
Program’’ ::= Highlight
Highlight ::= highlight lbracket variable rbracket 
```

Preden začnemo z implementacijo jezika preverimo, da je jezik **LL(1)** oziroma, da se lahko na podlagi naslednjega žetona (token-a) vedno enolično odločimo za produkcijo.

![image](https://github.com/aljosaferi/DD-Dokumentacija/assets/148013468/e2a10242-66d4-4a95-9728-d36a356f4b46)

![image](https://github.com/aljosaferi/DD-Dokumentacija/assets/148013468/68d7bd57-95dd-433f-a66b-4c75f13249e7)

---

## Zapiši 10 testnih primerov [[DD-22]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-22)

Da lahko pravilno delovanje prevajalnika testiramo napišemo 10 testnih primerov.

5 pravilnih ✅ 

```
city jan {
    restaurant zlatiLev {
        name: "Zlati Lev"
        shape: {
            ( 15.640940930917878 , 46.55810326394567 );
            ( 15.640757235474837 , 46.55810266530884 );
            ( 15.640768553203827 , 46.55798593096608 );
            ( 15.640957472213131 , 46.557991318710435 );
        }
        marker: point[ ( 15.64087382494591 , 46.55805728897575 ) ]
        routes: [
            road {
                name: "Dostave Zlatega leva 1"
                shape: {
                    line[(15.64104315485315 , 46.55799650601608), (15.641069365377518 , 46.55811605765908)];
                    bend[(15.641142754847408 , 46.55826985235058), (15.641070239062486, 46.558114255375216), 45];
                    line[(15.641142754847408 , 46.55826985235058), (15.641330596943618, 46.55823440751897)];
                }
            };
        ]
    }
};
```

5 nepravilnih ❌  

```
city jan {
    restaurant zlatiLev {
        name: "Zlati Lev"
        shape: {
            ( 15.640940930917878 , 46.55810326394567 );
        }
        routes: [

        ]
    }
};
```

---

# Načrtovanje jezika

## Kot uporabnik želim napisati program, ki bo izrisal ceste, točke, stavbe in poti [[DD-188]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-22)

Prevajalnik napišemo v programskem jeziku **Kotlin**, zanj pa potrebujemo naslednje:
* Leksikalni analizator
* Sintaktični analizator
* Izgradnja abstraktnega sintaktičnega drevesa
* Ovrednotenje drevesa in izris objektov mesta

### Ustvariti leksikalni analizator [[DD-190]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-190)

Prvi korak pri razvijanju prevajalnika je **Leksikalni analizator**. Naloga leksikalnega analizatorja je branje vhodnih znakov in razdelitev besed na **leksikalne enote** - **žetone** (token-e).

Začnemo tako, da navedemo vse možne veljavne žetone, ki jih opišemo s pomočjo enum razreda **Symbol**

```kotlin
enum class Symbol {
    EOF,
    SKIP,
    CONST,
    VARIABLE,
    EQUALS,
    TYPE_NUMBER,
    TYPE_STRING,
    TYPE_COORDINATE,
    TYPE_LIST,
    LTHAN,
    MTHAN,
    CITY,
    BLOCK_START,
    BLOCK_END,
    NAME,
    COLON,
    //...
}
```

Nato implementiramo **končni avtomat** kot objekt. V končnem avtomatu definiramo stanja in končna stanja.

```kotlin
object ForForeachFFFAutomaton: DFA {
    override val states = (1 .. 126).toSet()
    override val alphabet = 0 .. 255
    override val startState = 1
    override val finalStates = setOf(
        1, 2, 3, 4, 5, 6, 7, 8, 9, 10,
        11, 12, 13, 14, 15, 16, 17, 18, 19, 20,
        21, 22, 23, 24, 25, 26, 27, 28, 29, 30,
        31, 32, 33, 34, 35, 36, 37, 38, 39, 40,
        41, 42, 43, 44, 45, 46, 47, 48, 49, 50,
        51, 52, 53, 54, 55, 56, 57, 58, 59, 60,
        61, 62, 63, 64, 65, 66, 67, 68, 69, 70,
        71, 72, 73, 74, 75, 76, 77, 78, 79, 80,
        81, 82, 83, 84, 85, 86, 87, 88, 89, 90,
        91, 92, 93, 94, 95, 96, 97, 98, 99, 100,
        101, 102, 103, 104, 105, 106, 107, 108, 109, 110,
        111, 112, 113, 114, 115, 116, 117, 118, 119, 120,
        121, 122, 123, 124, 125, 126
    )
```

Avtomatu dodamo metodo **setTransition**, s katero bomo definirali vse možne prehode stanj. Metoda prejme **začetno stanje**, **znak** oziroma **kodo znaka na vhodu** in **stanje, v katero preidemo**.

```kotlin
private fun setTransition(from: Int, code: Int, to: Int) {
   transitions[from][code + 1] = to
}
```

Znotraj bloka **init** ročno definiramo **vse dovoljene prehode** glede na **BNF**.

```kotlin
//{0..9}
        for (i in 0 until 10) {
            setTransition(1, i+48, 2)
        }
        //{0..9}+
        for (i in 0 until 10) {
            setTransition(2, i+48, 2)
        }
        //{0..9}+.
        for (i in 0 until 10) {
            setTransition(2, '.', 3)
        }
        //{0..9}+.{0..9}
        for (i in 0 until 10) {
            setTransition(3, i+48, 4)
        }
        //{0..9}+.{0..9}+
        for (i in 0 until 10) {
            setTransition(4, i+48, 4)
        }
//...
```

Nazadnje še povežemo vsa **končna stanja** z njihovimi **leksemi** oziroma **leksikalnimi simboli**.

```kotlin
setSymbol(2, Symbol.REAL)
setSymbol(4, Symbol.REAL)
setSymbol(5, Symbol.LTHAN)
setSymbol(6, Symbol.MTHAN)
setSymbol(7, Symbol.BLOCK_START)
setSymbol(8, Symbol.BLOCK_END)
setSymbol(9, Symbol.COLON)
setSymbol(10, Symbol.LSQ_BRACKET)
setSymbol(11, Symbol.COMMA)
//...
setSymbol(126, Symbol.RADIUS)
```

Nato dodamo podatkovni razred **Token**, ki predstavlja prebran simbol in njegov leksem. Prav tako vsebuje vrstico in stolpec, kjer je bil žeton prebran.

```kotlin
data class Token(val symbol: Symbol, val lexeme: String, val startRow: Int, val startColumn: Int)
```

S pomočjo zgoraj ustvarjenih objektov in razredov implementiramo **analizator** oziroma **skener**. Skener prejme končni avtomat in tok znakov na vhodu. Glede na prehode stanj, ki so definirani v končnem avtomatu, analizator vhodni niz razdeli na žetone.

```kotlin
class Scanner(private val automaton: DFA, private val stream: InputStream) {
    private var last: Int? = null
    private var row = 1
    private var column = 1

    private fun updatePosition(code: Int) {
        if (code == NEWLINE) {
            row += 1
            column = 1
        } else {
            column += 1
        }
    }

    fun getToken(): Token {
        val startRow = row
        val startColumn = column
        val buffer = mutableListOf<Char>()

        var code = last ?: stream.read()
        var state = automaton.startState
        while (true) {
            val nextState = automaton.next(state, code)
            if (nextState == ERROR_STATE) break // Longest match

            state = nextState
            updatePosition(code)
            buffer.add(code.toChar())
            code = stream.read()
        }
        last = code // The code following the current lexeme is the first code of the next lexeme

        if (automaton.finalStates.contains(state)) {
            val symbol = automaton.symbol(state)
            return if (symbol == Symbol.SKIP) {
                getToken()
            } else {
                val lexeme = String(buffer.toCharArray())
                Token(symbol, lexeme, startRow, startColumn)
            }
        } else {
            throw Error("Invalid pattern at ${row}:${column}")
        }
    }
}
```

### Ustvariti sintaktični analizator [[DD-191]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-191)

**Sintaktični analizator** je programska komponenta, ki sprejme **žetone**, ki jih ustvari **leksikalni analizator**, in jih uporabi za preverjanje skladnosti z gramatiko programskega jezika. Naloga sintaktičnega analizatorja je zagotoviti, da vhodni program ustreza pravilom jezika.

Definiramo izjemo, ki se sproži, če pride med sintaktično analizo do napake. Poimenujemo jo **ParseException** (deduje iz razreda **Exception**). Izjema izpiše žeton, pri katerem je prišlo do napake, in lokacijo v programu (vrstica in stolpec).

```kotlin
class ParseException(symbol: Symbol, lexeme: String, row: Int, column: Int) : Exception("PARSE ERROR (${name(symbol)}, $lexeme) at $row:$column")
```

Napišemo razred **Parser**, ki predstavlja **sintaktični analizator**. parser kot parameter prejme leksikalni analizator, ki mu zagotavlja žetone. parser ima instančno spremenljivko **last**, ki predstavlja zadnji prebrani žeton. Prav tako definiramo metodo **panic**, ki jo bomo klicali ob napaki.

```kotlin
class Parser(private val scanner: Scanner) {
    private var last: Token? = null

    private fun panic(): Nothing =
        last?.let { throw ParseException(it.symbol, it.lexeme, it.startRow, it.startColumn) } ?: error("cannot happen")

    //...
}
```

Nato glede na BNF gramatike implementiramo metode, kjer preverjamo pravilnost žetonov. Če je na vhodu pravilen žeton, ga preberemo in nadaljujemo z naslednjo metodo oziroma **produkcijo**.

```kotlin
fun MAIN(): MAIN_PROGRAM_PRIME_PRIME {
        last = scanner.getToken()
        val result = MAIN_PROGRAM()
        return when (last?.symbol) {
            Symbol.EOF -> result
            else -> panic()
        }
    }
```

Ko se odločamo med večimi produkcijami, uporabimo izraz **when**, kjer glede na zadnji žeton izberemo naslednjo produkcijo.

```groovy
Declaration’ ::= Type variable equals Expression
Declaration’ ::= List variable equals ListContent

Type ::= type_number
Type ::= type_string
Type ::= type_coordinate

List ::= type_list lthen Type mthan
```

```kotlin
fun DECLARATION_PRIME(): MAIN_PROGRAM_PRIME_PRIME {
    return when (last?.symbol) {
        Symbol.TYPE_COORDINATE -> {
            parseTerminal(Symbol.TYPE_COORDINATE)
            val variable = Variable(parseTerminal(Symbol.VARIABLE))
            parseTerminal(Symbol.EQUALS)
            val coord = COORD()
            Declaration(variable, coord)
        }
        Symbol.TYPE_STRING -> {
            parseTerminal(Symbol.TYPE_STRING)
            val variable = Variable(parseTerminal(Symbol.VARIABLE))
            parseTerminal(Symbol.EQUALS)
            val string = STRING()
            Declaration(variable, string)
        }
        Symbol.TYPE_NUMBER -> {
            parseTerminal(Symbol.TYPE_NUMBER)
            val variable = Variable(parseTerminal(Symbol.VARIABLE))
            parseTerminal(Symbol.EQUALS)
            val expr = parseAdditive()
            Declaration(variable, expr)
        }
        Symbol.TYPE_LIST -> {
            val listType = LIST() //tip list
            parseTerminal(Symbol.EQUALS)
            val listContent = LISTCONTENT()
            Declaration(listType, listContent)
        }
        else -> panic()
    }
}
```

Enako storimo za vse produkcije.

### Med razpoznavanjem zgraditi abstraktno sintaktično drevo [[DD-192]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-192)

Da lahko zgradimo **abstraktno sintaktično drevo**, moramo najprej za produkcije definirati razrede. Vendar pa nam tega ni treba storiti za vmesne produkcije, kjer ni terminalov. Razrede si zgolj pripravimo s praznimi metodami, saj jih bomo implementirali v sklopu naslednjega opravila.

Spodaj je primer razreda za produkcijo City, ki zajema celoten program. Razred je implementiran tako, da se konstrukti v mestu shranijo rekurzivno. Za lažje testiranje pravilnosti programa pa si definiramo metodo **toString()**, ki zgolj izpiše program.

```
class City(private val variable: Variable, private val cityInside: MAIN_PROGRAM_PRIME_PRIME): MAIN_PROGRAM_PRIME_PRIME {
    override fun toString(): String {
        return "$cityInside"
    }

    override fun toGeoJSON(indent: Int): String {
        //TODO
    }
}
```

Podobno storimo za ostale produkcije.

Nato posodobimo **sintaktični analizator** tako, da sproti gradi **abstraktno sintaktično drevo**

```kotlin
fun CITY(): MAIN_PROGRAM_PRIME_PRIME {
    return when (last?.symbol) {
        Symbol.CITY -> {
            parseTerminal(Symbol.CITY)
            val variable = Variable(parseTerminal(Symbol.VARIABLE))
            parseTerminal(Symbol.BLOCK_START)
            val cityInside = CITY_PRIME()
            parseTerminal(Symbol.BLOCK_END)
            City(variable, cityInside)
        }
        else -> panic()
    }
}
```

### Implementiraj transformacijo abstraktnega sintaktičnega drevesa v geoJSON format [[DD-193]](https://kompajler.atlassian.net/jira/software/projects/DD/boards/1/timeline?selectedIssue=DD-193)

Definiramo metode toGeoJSON() za vse razrede, ki gradijo **abstraktno sintaktično drevo** v skladu s formatom geoJSON. tabularji sicer niso obvezni ampak jih uporabimo za večjo berljivost. 

```kotlin
override fun toGeoJSON(indent: Int): String {
    var string = "\t".repeat(indent) + "[\n"

        string += "\t".repeat(indent + 1) + "${left.eval(emptyMap())},\n" +
                  "\t".repeat(indent + 1) + "${right.eval(emptyMap())}\n"

    string +=    "\t".repeat(indent) + "]"

    return string
}
```
 



