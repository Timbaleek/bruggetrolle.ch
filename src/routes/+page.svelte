<script lang="ts">
    import Titlebar from "$lib/Titlebar.svelte";

    import IbfddCast2 from "$lib/assets/title/IbfddCast2.jpg";
    import KvUCast from "$lib/assets/title/KvUCast.jpg";
    // @ts-ignore - vite-imagetools handles this query import at build time.
    import heroPhoto from "$lib/assets/title/bruggetrolle2026tshirts.jpg?w=1600&format=webp";

    import Kvu_plakat from "$lib/assets/current/KeinerVonUns_Plakat18.jpg";
    import Einladung1 from "$lib/assets/title/einladungsflyerNeuKlein.jpg";
    import Ensemble2026 from "$lib/assets/title/ensemble2026.jpg";
    import ErsteProbe from "$lib/assets/title/ersteProbe.jpeg";
    import ArticleList from "../lib/ArticleList.svelte";
    import Ibfdd_plakat from "$lib/assets/highlights/Ibfdd_plakat.jpg";
    import Impro from "$lib/assets/title/impro.jpg";
    import Impro2 from "$lib/assets/title/impro2.jpg";
    import BruggetrolleLabor from "$lib/assets/title/bruggetrolle_labor_logo_3.png";
    import IBB_Booster from "$lib/assets/title/ibb_1000.jpg";
    import gv2026 from "$lib/assets/title/gv2026.jpg";
    import SkalaPlakat from "$lib/assets/highlights/skalaPlakat.jpg";

    import aesvebz_end from "$lib/assets/title/aesvebz_end.jpg";
    import schnupperprobe2026 from "$lib/assets/title/schnupperprobe2026.jpg";

    const items = [
        {
            title: "Eine erfolgreiche Schnupperprobe!",
            subtitle:
                "Wir haben an der Schnupperprobe am Freitag drei neue Gesichter kennengelernt.",
            date: "14. November 2026",
            description:
                "Wir durften an der Schnupperprobe drei neue Schauspielerinnen kennenlernen, haben uns bei einem Ballspiel besser kennengelernt und bei den Improspielen als grössere Gruppe die Bühne bespielt. Es war wie immer eine grosse Freude. Falls Du den Termin verpasst hast, kannst Du Dich trotzdem gerne bei uns per E-Mail oder Instagram melden, damit wir Dich zu einer anderen Gelegenheit kennenlernen können.",
            image: schnupperprobe2026,
        },
        {
            title: 'Das wars mit: "Auf einer Skala von 1 bis 10".',
            subtitle:
                "Nach einem erfolgreichen Aufführungswochenende mit über 100 Zuschauern sind wir bereits in den Vorbereitungen für die nächste Produktion.",
            date: "8. November 2026",
            description:
                "Das waren tolle Aufführungen! Während 70 Minuten wurden witzige Szenen aus den Leben von Patienten und Pflegekräften gezeigt. Eine tanzende Pflegerin, viele überforderte Ärzte und eine Massenpanik im Wartezimmer später verbeugten sich die acht Schauspieler bei Applaus auf der Bühne. Wir durften über 100 Zuschauer begrüßen. Vielen Dank an alle Helfer, Zuschauer, Schauspieler und Unterstützer, die unsere Leidenschaft möglich machen! Wir freuen uns schon darauf, euch bei der nächsten Produktion im Frühling 2027 wieder zu sehen.",
            image: aesvebz_end,
        },
        {
            title: "Neue Schnupperproben stehen an!",
            subtitle:
                "Am Freitag 13. November 2026 um 20:15 Uhr in der Turnhalle in Lauffohr (Brugg).",
            date: "1. November 2026",
            description:
                "Hiermit laden wir Dich herzlich dazu ein, an unseren nächsten Schnupperproben teilzunehmen! Wenn Du das erste Mal oder wieder auf der Bühne stehen möchtest, oder im Hintergrund an einer Produktion mitwirken willst, komm gerne zu unserer nächsten Schnupperprobe vorbei. Am Freitag 13. November 2026 um 20:15 Uhr in der Turnhalle in Lauffohr (Brugg) werden wir uns bei Improtheaterspielen kennenlernen. Bei Fragen oder zur Anmeldung kannst Du Dich gerne per E-Mail bei vorstand@bruggetrolle.ch melden. Wir freuen uns auf Dich!",
            image: Impro2,
            buttonText: "Melde dich hier an!",
            buttonHref: "https://www.bruggetrolle.ch/contact",
        },
        {
            title: "Unsere aktuelle Produktion: Auf einer Skala von 1 bis 10",
            subtitle:
                "Bruggetrolle Labor präsentiert: Kurzszenen und Sketches basierend auf realen Erfahrungen von chonisch kranken Patienten.",
            date: "20. September 2026",
            description:
                "Ein selbstgeschriebenes Stück über das schweizer Gesundheitssystem basierend auf echten Erfahrungen von chronisch kranken Patienten, die alle nur wollen, dass ihnen geholfen wird. In diversen Kurzszenen und Sketches wird auf humorvolle Art und Weise gezeigt, was im Gesundheitssystem alles schieflaufen kann. Von mühsamen Patienten über überfordertes Pflegepersonal bis hin zu inkompetenten oder gar übergriffigen Ärzten ist alles dabei. Mit diesem neuen Stück startet der Theaterverein Brugetrolle diesen Herbst die neue Produktionsreihe «Bruggetrolle Labor», welche experimentelle Stücke von einer Dauer von circa einer Stunde auf die Bühne bringen wird und ohne den massiven Aufwand einer vollen Produktion unsere Theaterlust stillen kann. Der Eintritt ist frei, wir freuen uns aber über Spenden in unserer Kollekte und Ihre Konsumation an unserer Bar, um zukünftige Produktionen zu ermöglichen. Vor und nach der Aufführung haben wir einen Kuchen- und Getränkeverkauf. Die Aufführungen finden am Samstag 7. November um 19 Uhr, Türöffnung 18:30 und am Sonntag 8. November um 17 Uhr, Türöffnung 16:30 in der Turnhalle Au in Lauffohr nahe Brugg statt. Wir freuen uns darauf, euch bei unseren Vorstellungen begrüßen zu dürfen!",
            image: SkalaPlakat,
        },
        {
            title: "Wir stellen vor: Bruggetrolle Labor",
            subtitle:
                "Die kürzeren Produktionen des Vereins, die in einem kleineren Rahmen stattfinden.",
            date: "4. September 2026",
            description:
                "Damit wir auch zwischen den grossen Produktionen im Frühling unsere Theaterlust ausleben können, haben wir das Bruggetrolle Labor ins Leben gerufen. Hier werden kürzere Produktionen in einem kleineren Rahmen oder experimenteller Natur stattfinden.",
            image: BruggetrolleLabor,
        },
        {
            title: "Neue Schnupperproben stehen an!",
            subtitle:
                "Am 22. und 29. Mai 2026 jeweils um 20:15 Uhr in der Turnhalle in Lauffohr finden unsere nächsten Schnupperproben statt.",
            date: "18. April 2026",
            description:
                "Hat dich an unserer Aufführung die Theaterlust gepackt? Oder willst du schon länger mal auf der Bühne stehen? Möchtest du zusammen ein Stück erarbeiten? Oder unverbindlich mal reinschnuppern, um zu sehen, ob es dir gefällt? Dann komm doch zu unseren nächsten Schnupperproben am 22. und 29. Mai 2026 jeweils um 20:15 Uhr in der Turnhalle in Lauffohr vorbei! Wir werden Kennenlernspiele und Improtheater machen. Melde dich per E-Mail oder Instagram an. Wir freuen uns auf dich!",
            image: Impro,
            buttonText: "Kontaktiere uns für Anmeldung oder Fragen!",
            buttonHref: "https://www.bruggetrolle.ch/contact",
        },
        {
            title: "2. Generalversammlung",
            subtitle:
                "Rückblick auf ein erfolgreiches Jahr und Planung der nächsten Produktionen",
            date: "8. Mai 2026",
            description:
                "An unserer zweiten Generalversammlung wurde auf das erfolgreiche Jahr zurückgeblickt, die Finanzen für das nächste Jahr besprochen und die nächsten Produktionen und Anschaffungen geplant. Jessica ist aus dem Vorstand zurückgetreten und wird von Kevin ersetzt, der sich nun um Social Media und Marketing kümmern wird. Es kommen in diesem Jahr zwei spannende Produktionen auf uns zu! Und es wird vielleicht erste T-Shirts für die Mitglieder geben. ",
            image: gv2026,
        },
        {
            title: "IBB Booster Gewinn",
            subtitle: "Die IBB unterstützt unseren Verein mit 1000 CHF!",
            date: "29. April 2026",
            description:
                "Wir freuen uns sehr, durch unsere Teilnahme am IBB Booster Wettbewerb 1000 Franken gewonnen zu haben! Das gibt uns den Spielraum im Budget in unsere Technik zu investieren, Scheinwerfer zu kaufen und damit unsere Aufführungen aufleuchten zu lassen! Vielen Dank an die IBB für diese Unterstützung!",
            image: IBB_Booster,
        },
        {
            title: "Die Aufführungen von (K)einer von uns sind vorbei!",
            subtitle:
                "Bei 4 Aufführungen durften wir über 200 Zuschauer*innen begrüssen. Danke an alle, die dabei waren! ",
            date: "29. März 2026",
            description:
                "Die Aufführungen von (K)einer von uns waren ein voller Erfolg! Es war schön, zusammen auf der Bühne zu stehen und so viele von euch im Publikum zu sehen. Die Aufführungen wurden aufgezeichnet und sogar live übertragen, woraus ein Film entstehen wird. Jetzt geht es nach einer kurzen Pausean die Planung der nächsten Produktion!",
            image: KvUCast,
        },
        {
            title: "Unsere letzte Produktion: Keiner von uns.",
            subtitle:
                "Das Stück wird am 21. und 28. um 18:30 und am 22. und 29. März 2026 um 16:00 in der Turnhalle Au in Lauffohr aufgeführt.",
            date: "31. Dezember 2025",
            description:
                "Unsere aktuelle Produktion ist unser selbstgeschriebenes                Theaterstück Keiner von uns. Eine Fremde kommt in ein scheinbar ruhiges Dorf - und plötzlich gerät das Gleichgewicht ins Wanken. Ihre Anwesenheit löst Fragen aus, bringt Konflikte an die Oberfläche und stellt Beziehungen auf die Probe. Was zunächst wie Neugier wirkt, wird schnell zu Misstrauen, Gerüchten und gegenseitigen Verdächtigungen. Während die Dorfgemeinschaft versucht, Kontrolle zu behalten, zeigt sich: Hinter der Ordnung liegen Geheimnisse, die lange verborgen waren. Die Fremde wird zum Mittelpunkt eines Geschehens, das niemand mehr stoppen kann.",
            image: Kvu_plakat,
        },
        {
            title: "Unser Ensemble steht fest!",
            subtitle:
                "Diese 6 Schauspieler*innen werden bei der Produktion im Frühling 2026 dabei sein.",
            date: "23. September 2025",
            description:
                "Nach einigen Schnupperproben, wo wir auch einigie neue Mitglieder begrüssen durften, stehen nun die Schauspieler*innen für unsere nächste Produktion fest. Wir haben schon angefangen, das Stück zu schreiben und erarbeiten Rollen und ihre Geheimnisse. Nach den Herbstferien geht es weiter mit Proben, die immernoch ein Stück Impro beinhalten werden, sich aber immer mehr der Ausarbeitung des Stücks widmen werden. Wenn Du uns erst jetzt entdeckt hast, kannst Du immernoch ungebunden vorbeikommen.",
            image: Ensemble2026,
        },
        {
            title: "Erste Schnupperprobe",
            subtitle: "Kennenlernen und Improspiele",
            date: "15. August 2025",
            description:
                "Auf der Bühne in der Turnhalle in Lauffrohr (Brugg) fand am Freitagabend unsere erste Schnupperprobe statt. Wir durften drei neue Mitglieder, Leon, Kevin und Jara begrüssen. Lara hat ein Körper und Spracheinwärmen geleitet, Tim und Melanie die darauffolgenden Improspiele - darunter 'grosses Kino', 'Geschichte von drei Leichen' und ein Text, der in verschiedenen Emotionen interpretiert werden konnte. Es wurden schöne Geschichten gesponnen, gespielt und gelacht. Wir laden dich gerne für unsere nächste Schnupperprobe ein. Komm doch vorbei, lerne uns kennen und mach bei den Improspielen mit. Wir freuen uns auf dich!",
            image: ErsteProbe,
        },
        {
            title: "Neue Mitglieder",
            subtitle: "Wir suchen neue Mitglieder!",
            date: "Juli 2025",
            description:
                "Wir sind der neu gegründete Theaterverein Bruggetrolle - ein junges, motiviertes Team mit einem Altersdurchschnitt von etwa 25 Jahren. Bei uns sind alle ab 18 Jahren herzlich willkommen, egal ob mit Erfahrung oder zum ersten Mal auf der Bühne. Wir freuen uns auf neue Mitglieder, die mit uns proben, lachen und gemeinsam auf der Bühne stehen wollen. Haben wir dein Interesse geweckt? Dann melde dich an und komm ganz unverbindlich zu einer unserer Schnupperproben: Zur Anmeldung oder bei Fragen, melde dich bei: vorstand@bruggetrolle.ch",
            image: Einladung1,
        },
        {
            title: "Vereinsgründung",
            subtitle: "Der Verein ist gegründet!",
            date: "5. April 2025",
            description:
                "Wir haben uns als Theaterverein Bruggetrolle gegründet und freuen uns auf eine spannende Zeit mit vielen tollen Produktionen.",
            image: IbfddCast2,
        },
        {
            title: "Ich bin für dich da.",
            subtitle: "Die erste Produktion des Vereins.",
            date: "15.-23. Juni 2024",
            description:
                "Unsere erste Produktion als Verein. Wir haben uns sehr gefreut, wieder auf der Bühne zu stehen. Aufgeführt wurde 'Ich bin für dich da.', ein selbstgeschriebenes Stück, das die Beziehung zwischen Geschwistern und ihren Schutzengeln thematisiert.",
            image: Ibfdd_plakat,
        },
    ];

    let firstItem = items.slice(0, 1);
    let otherItems = items.slice(1);
</script>

<div class="tile">
    <section class="hero is-primary is-small">
        <!-- Hero head: will stick at the top -->
        <div class="hero-head">
            <Titlebar></Titlebar>
        </div>

        <figure class="image is-fullwidth">
            <img src={heroPhoto} alt="Gruppenfoto" />
        </figure>

        <div class="hero-body">
            <div class="container has-text-centered">
                <h1 class="cover-text is-size-1 has-text-white">
                    Wir sind BRUGGETROLLE
                </h1>
            </div>
        </div>
    </section>
</div>

<div class="section pb-0">
    <div class="container">
        <h1 class="title is-3">News</h1>

        <div class="">
            <ArticleList items={firstItem}></ArticleList>
            <!-- <ArticleList items={firstItem} featured={true}></ArticleList> -->
        </div>
    </div>
</div>

<div class="section pt-0">
    <div class="container">
        <ArticleList items={otherItems}></ArticleList>
    </div>
</div>

<style>
    :root {
        .cover-text {
            font-family: "Chau Philomene One", sans-serif;
        }
    }
</style>
