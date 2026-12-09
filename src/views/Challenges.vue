<template>
  <div id="schedule" class="under-header padding-bottom">
     <div class="container">
      <div class="panel large">
        <h1>Accés a Marenostrum 5</h1>
        <p>
          <br>
          Si per poder desenvolupar millor el teu repte necessites accés a MareNostrum5 durant aquest cap de setmana, el pots demanar contactant a qualsevol organizer al canal d' <span>#ajuda</span> de l'Slack i t'ajudaran a aconseguir accés. Només es podrà donar un compte per equip.<br><br>
          Això ha estat possible gràcies al Barcelona Supercomputing Center (BSC-CNS)!
          <br>
          <br>
        </p>
      </div>
     </div>
     <div class="container">
        <div class="panel large">
        <h1 class="activity-title">REPTES</h1>
        </div>
     </div>
    <div class="container">
      <div class="panel large">
        <h1>Menjar i respirar amb seguretat: quan és el moment de la gastrostomia en l'ELA?</h1>
        <div class="text-centered">
          <p class="icon"><i class="fab fa-slack" aria-hidden="true"></i></p>
          <span>repte-menjar-i-respirar-amb-seguretat</span>
        </div>
        <div>
          <p class="margin-bottom">
Imagineu que cada àpat es converteix en un esforç. A mesura que avança l'esclerosi lateral amiotròfica (ELA), moltes persones tenen disfàgia (cada cop més dificultat per empassar), perden pes i corren el risc que el menjar els passi a la via respiratòria. La gastrostomia, un petit tub que permet alimentar-se directament a l'estómac, els ajuda a mantenir-se ben nodrits, hidratats i a menjar amb tranquil·litat. La dificultat és decidir quan col·locar-la. Alhora que costa més empassar, els músculs de la respiració també es van afeblint, i molts pacients acabaran necessitant ventilació no invasiva. Si s'espera massa, la persona pot arribar desnodrida i amb una respiració tan feble que la intervenció esdevé arriscada. Si es fa massa aviat, s'avança un procediment que potser encara no calia. Podem anticipar, per a cada persona amb ELA, quan arribarà el moment de la gastrostomia i si la respiració es deteriorarà abans?"
          <div>
            <h3 class="margin-bottom">Punt de vista tecnològic</h3>
            <p>
Us proposem, per exemple:
<ol>
<li>Predir, a partir de dades que es recullen habitualment a la consulta (l'escala funcional ALSFRS-R, el pes, la funció respiratòria…), quan una persona començarà a tenir problemes nutricionals importants.</li>
<li>Predir quan la funció respiratòria arribarà als criteris d'inici de la ventilació no invasiva, i si això passarà abans que els problemes nutricionals, cas en què convindria avançar la gastrostomia.</li>
<li>Actualitzar aquestes prediccions a cada nova visita, aprofitant tota la informació acumulada.</li>
<li>Presentar-ho de manera entenedora per al neuròleg, el pacient i la família: una app, un tauler, una visualització de l'evolució</li>
<li>…</li>
</ol>
Podeu fer servir estadística, aprenentatge automàtic, IA o qualsevol altre enfocament. Un bon punt de partida pot ser reproduir algun dels models ja publicats i intentar millorar-lo. Les solucions parcials també són benvingudes: una bona manera de visualitzar com evoluciona la malaltia ja seria un gran pas.
            </p>
          </div>
          <div class="margin-bottom">
            <h3 class="margin-bottom">Punt de vista de la salut</h3>
            <p>
L'ELA és una malaltia neurodegenerativa que afecta les neurones que controlen els músculs. No hi ha dues persones que evolucionin igual: en algunes la deglució o la respiració s'afecten en pocs mesos, en altres trigaran anys. Les guies clíniques recomanen col·locar la gastrostomia abans que la funció respiratòria es deteriori, i iniciar la ventilació no invasiva quan apareixen uns criteris ben establerts, com la caiguda de la capacitat pulmonar o la dificultat per respirar estirat. Ja hi ha alguns models que ajuden a predir qui necessitarà una gastrostomia en els propers mesos (Lizio et al., 2026). Però s'han desenvolupat amb pocs pacients, fan una sola predicció en un moment concret i no tenen en compte alhora com evolucionaran la nutrició i la respiració. Una eina que s'actualitzés a cada visita i avisés amb mesos d'antelació permetria parlar-ne amb calma amb el pacient i la família, programar la gastrostomia i la ventilació en el millor moment i evitar procediments d'urgència.
            </p>
          </div>
          <br>
          <p>
            <strong>Premi: </strong>
            L'equip guanyador d'aquest repte obtindrà un premi de 100 euros (màxim 4 persones per equip). Podeu trobar les bases de <i>Judging</i> a l'apartat de <i>Regles</i>.
          </p>
          <br>
          <div class="margin-bottom text-centered">
            <b>Proposa:</b> <span>IDIBELL</span>
          </div>
        </div>
      </div>
      <div class="panel large">
        <h1>Demà, millor</h1>
        <div class="text-centered">
          <p class="icon"><i class="fab fa-slack" aria-hidden="true"></i></p>
          <span>repte-demà-millor</span>
        </div>
        <div>
          <p class="margin-bottom">
Les malalties neurodegeneratives transformen la vida quotidiana de manera sovint imprevisible. La fatiga, els símptomes fluctuants i la necessitat creixent de suport dificulten la planificació del dia a dia i poden limitar l’autonomia, la vida laboral i les relacions socials. Alhora, una part important del cost de conviure amb la malaltia —teràpies, desplaçaments, adaptacions i cures— recau directament sobre les persones afectades i les seves famílies, sense quedar prou reflectida en les dades ni en les polítiques de suport. El repte és crear una solució digital que ajudi les persones a anticipar com poden trobar-se, comprendre millor els factors que influeixen en els seus símptomes i fer visible el cost real que assumeixen. A partir de registres personals i dades ambientals, la solució haurà d’aprendre patrons individuals, oferir prediccions comprensibles i convertir l’experiència quotidiana en informació útil per a les persones, els professionals sanitaris i la recerca.
          <div>
            <h3 class="margin-bottom">Punt de vista tecnològic</h3>
            <p>
Dissenyar un prototip d’aplicació mòbil que integri dades personals i ambientals per generar prediccions individualitzades i explicables sobre l’evolució dels símptomes. La solució haurà d’incloure: Registre àgil i accessible: recollida diària de símptomes, fatiga, son, estrès i activitat física en menys de 30 segons, amb recursos de gamificació que afavoreixin l’adherència. Integració de dades ambientals: incorporació automàtica de variables meteorològiques com la temperatura, la humitat, la pressió atmosfèrica i les variacions brusques de temperatura. Predicció personalitzada i interpretable: model que identifiqui patrons individuals i estimi el risc de determinats símptomes, mostrant els factors que contribueixen a la predicció. Mòdul de cost ocult: registre de despeses associades a la malaltia, dates de sol·licitud i resolució dels ajuts, i càlcul del cost assumit abans de rebre'ls. Privacitat i ús responsable de les dades: consentiment explícit i granular, protecció de dades de salut i disseny orientat a la recerca. El prototip es podrà desenvolupar amb dades sintètiques calibrades amb la literatura i l’experiència de pacients, i explorar dades obertes com Floodlight Open i dades meteorològiques històriques. </p>
          </div>
          <div class="margin-bottom">
            <h3 class="margin-bottom">Punt de vista de la salut</h3>
            <p>
Com podem ajudar les persones amb esclerosi múltiple —i, potencialment, altres malalties neurodegeneratives com l’ELA— a conviure amb més autonomia amb una simptomatologia variable i difícil de preveure? La solució ha de permetre que la persona reconegui els seus patrons i possibles desencadenants, planifiqui millor l’activitat i el descans, i disposi d’informació longitudinal útil per compartir amb els professionals sanitaris. També ha de contribuir a quantificar la càrrega econòmica i de cures que assumeixen les persones i les famílies mentre esperen el reconeixement de la discapacitat o la dependència i l’accés als ajuts. L’objectiu no és substituir el diagnòstic ni les decisions clíniques, sinó reforçar l’autoconeixement, l’autonomia i la presa de decisions compartida, i generar evidència que contribueixi a millorar l’atenció i les polítiques de suport.  </p>
          </div>
          <br>
          <p>
            <strong>Premi: </strong>
            L'equip guanyador d'aquest repte obtindrà un premi de 100 euros (màxim 4 persones per equip). Podeu trobar les bases de <i>Judging</i> a l'apartat de <i>Regles</i>.
          </p>
          <br>
          <div class="margin-bottom text-centered">
            <b>Proposa:</b> <span>Hospital del Mar</span>
          </div>
        </div>
      </div>
      <div class="panel large">
        <h1>Plan Better, Research Better</h1>
        <div class="text-centered">
          <p class="icon"><i class="fab fa-slack" aria-hidden="true"></i></p>
          <span>repte-plan-better-research-better</span>
        </div>
        <div>
          <p class="margin-bottom">
Participar en un estudi de recerca o assaig clínic sobre Alzheimer i altres malalties neurodegeneratives pot convertir-se en una petita cursa d’obstacles. Una mateixa persona pot necessitar una (o múltiples) visites mèdiques, avaluacions neuropsicològiques, analítiques, proves d’imatge o puncions lumbars, entre d’altres. Cadascuna té una durada, uns requisits previs, unes incompatibilitats i unes disponibilitats diferents.</p>
          <div>
            <h3 class="margin-bottom">Punt de vista tecnològic</h3>
            <p>
El repte consisteix a transformar un problema real de planificació i optimització en una eina útil i intuïtiva. Els equips disposaran d’un conjunt de dades sintètiques amb les característiques del participant, les proves que ha de realitzar, la seva durada, disponibilitats, requisits previs i possibles incompatibilitats. A partir d’aquesta informació hauran de proposar un sistema capaç de generar una ruta eficient i, idealment, adaptar-la quan apareguin canvis o imprevistos. Es poden explorar tècniques de scheduling, optimització, intel·ligència artificial, visualització de dades, sistemes de recomanació o disseny d’interfícies. No busquem una tecnologia concreta, sinó una solució funcional, comprensible i adaptable a diferents circuits de recerca.</p>
          </div>
          <div class="margin-bottom">
            <h3 class="margin-bottom">Punt de vista de la salut</h3>
            <p>
La recerca en Alzheimer i altres malalties neurodegeneratives requereix sovint combinar moltes exploracions diferents. Aquesta complexitat és necessària científicament i assistencial, però no hauria de traduir-se en una càrrega innecessària per als pacients. Una millor planificació podria permetre concentrar diverses proves en una mateixa visita, reduir temps d’espera i desplaçaments, anticipar requisits i facilitar la comunicació amb els participants. Al mateix temps, ajudaria els equips de recerca a coordinar millor recursos i exploracions. L’objectiu final és molt senzill: fer possible una recerca i assistència d’alta complexitat sense complicar innecessàriament la vida de les persones implicades.  </p>
          </div>
          <br>
          <p>
            <strong>Premi: </strong>
            L'equip guanyador d'aquest repte obtindrà un premi de 100 euros (màxim 4 persones per equip). Podeu trobar les bases de <i>Judging</i> a l'apartat de <i>Regles</i>.
          </p>
          <br>
          <div class="margin-bottom text-centered">
            <b>Proposa:</b> <span>Hospital de Sant Pau</span>
          </div>
        </div>
      </div>
      <div class="panel large">
        <h1>MuscleDecode: desxifrant la ressonància muscular a nens amb malalties neuromusculars rares</h1>
        <div class="text-centered">
          <p class="icon"><i class="fab fa-slack" aria-hidden="true"></i></p>
          <span>repte-muscle-decode</span>
        </div>
        <div>
          <p class="margin-bottom">
Podem intrepretar el que ens expliquen els músculs? Les malalties neuromusculars deixen pistes en les imatges de ressonància magnètica. Alguns músculs acumulen greix, d'altres presenten inflamació o atròfia, i sovint aquestes alteracions segueixen patrons característics que poden ajudar a comprendre i identificar diferents malalties. Però reconèixer aquests patrons no és fàcil: requereix experiència, una observació detallada i la capacitat d'identificar anomalies característiques de malalties que el metge pot ser no havia vist mai. El repte consisteix a desenvolupar una eina capaç d'analitzar ressonàncies musculars, identificar alteracions i transformar allò que veu en una descripció clara i estructurada. Aquesta eina hauria d’ajudar a descriure patrons que, en el futur, podrien ajudar els professionals sanitaris a interpretar les imatges amb més precisió, rapidesa i objectivitat. Ens podeu ajudar a desxifrar el llenguatge dels músculs? </p>
          <div>
            <h3 class="margin-bottom">Punt de vista tecnològic</h3>
            <p>
Com podem transformar una imatge mèdica en una descripció comprensible de les anomalies que conté? Us proposem desenvolupar una eina capaç d'analitzar imatges de ressonància magnètica muscular de malalts pediàtrics amb malalties neuromuscular infreqüents i identificar i descriure les alteracions presents, de manera similar a com ho faria un especialista. La vostra solució, per example, podria combinar visió per computador, processament d'imatges mèdiques, aprenentatge automàtic, intel·ligència artificial generativa, etc. per tal d’aconseguir que el sistema:
<ul>
<li>Reconegui les estructures musculars: identifiqui músculs o grups musculars en imatges de ressonància magnètica.</li>
<li>Detecti anomalies: alteracions en la intensitat del senyal T1 que mesura la infiltració grassa o atròfia muscular.</li>
<li>Identifiqui patrons: analitzi la distribució de les anomalies i reconegui quins músculs estan afectats i quins es troben preservats.</li>
<li>Generi descripcions automàtiques: transformi els resultats de l'anàlisi en un informe estructurat, utilitzant llenguatge mèdic comprensible.</li>
<li>Faciliti la interpretació: compari la descripció obtinguda amb descripcions existents.</li>
</ul>
No cal resoldre TOT el problema! Els equips podran concentrar-se en una part del procés o combinar diferents tecnologies per construir un prototip funcional.
</p>
          </div>
          <div class="margin-bottom">
            <h3 class="margin-bottom">Punt de vista de la salut</h3>
            <p>
Dues malalties neuromusculars poden causar símptomes semblants en un nen i, en canvi, afectar músculs diferents. La ressonància permet veure-ho: en un múscul, el greix pot haver substituït part del teixit muscular, mentre que el múscul del costat es conserva gairebé intacte. Saber quins músculs estan afectats i quins es conserven dona pistes per orientar el diagnòstic. Aques diagnòstic pot ajudar a millorar la vida del pacient, les seves cures i evitar nou malalts a la seva familia. <br>
Reconèixer aquests patrons costa, fins i tot als especialistes. Hi ha cents de malalties diferents i algunes malalties són tan rares que potser és el primer cop que en veuen un cas, i la informació està repartida entre molts articles científics.<br>
El repte és crear una eina que descrigui, múscul per múscul i amb paraules clares, què es veu a la ressonància. Així, els professionals podran comparar la imatge amb altres casos i amb el que s’ha publicat, i tindran més pistes per arribar al diagnòstic.
</p>
          </div>
          <br>
          <p>
            <strong>Premi: </strong>
            L'equip guanyador d'aquest repte obtindrà un premi de 100 euros (màxim 4 persones per equip). Podeu trobar les bases de <i>Judging</i> a l'apartat de <i>Regles</i>.
          </p>
          <br>
          <div class="margin-bottom text-centered">
            <b>Proposa:</b> <span>Vall d'Hebron</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Challenges',
};
</script>

<style scoped>
.embed-container {
  position: relative;
  padding-bottom: 56.25%;
  height: 0;
  overflow: hidden;
  max-width: 100%;
}
.embed{
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
}
</style>
