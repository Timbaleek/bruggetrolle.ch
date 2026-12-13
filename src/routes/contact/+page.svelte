<script lang="ts">
    import BaseWrapper from "$lib/BaseWrapper.svelte";
    //import MailingListForm from "$lib/MailingListForm.svelte";
    import MailToVorstand from "$lib/MailToVorstand.svelte";
    import InstaQR from "$lib/assets/contact/bruggetrolle_qr.png";
    import gemeindefinder from "$lib/assets/contact/gemeindefinde-logo-icon.webp";
    import bruggWappen from "$lib/assets/contact/CHE_Brugg_COA.svg.webp";
</script>

<BaseWrapper>
    <h1 class="title is-1">Kontakt</h1>
    <p class="subtitle is-3">
        Hier kannst Du uns kontaktieren, wenn du Fragen hast oder mehr über uns
        erfahren möchtest.
    </p>
    <div class="content">
        <div class="columns is-variable is-8">
            <div
                class="column has-text-centered is-flex is-flex-direction-column is-align-items-center"
            >
                Wir sind ein neuer Verein mit einem Altersdurchschnitt von 25
                Jahren und freuen uns immer über neue Mitglieder. Bei uns sind
                alle ab 18 Jahren herzlich willkommen, egal ob mit Erfahrung
                oder zum ersten Mal auf der Bühne. Wir freuen uns auf neue
                Mitglieder, die mit uns proben, lachen und gemeinsam auf der
                Bühne stehen wollen. Haben wir dein Interesse geweckt? Dann
                melde dich an und komm ganz unverbindlich zu einer unserer
                Schnupperproben. Bei Anfragen, zögere nicht, uns eine E-Mail zu
                schreiben:<MailToVorstand />. Das Mitgliederformular ist hier zu
                finden:
                <a
                    href="/member-form"
                    target="_blank"
                    rel="noopener noreferrer"
                >
                    Mitgliederformular
                </a>.

                <!-- <MailingListForm></MailingListForm> -->
            </div>
            <div
                class="column has-text-centered is-flex is-flex-direction-column is-align-items-center"
            >
                Oder schreib' uns auf
                <span class="icon-text">
                    <span class="icon has-text-link">
                        <i class="fas fa-camera-retro"></i>
                    </span>
                    <span>
                        <a href="https://www.instagram.com/bruggetrolle/">
                            Instagram
                        </a>
                    </span>
                </span>.
                <div class="mt-4">
                    <figure class="qr-fixed">
                        <img src={InstaQR} alt="Instagram QR Code" />
                    </figure>
                </div>
            </div>
        </div>
        <div>
            <p class="has-text-centered is-flex is-align-items-center">
                Wir sind ein eingetragener Verein der Stadt Brugg:
            </p>
            <div class="columns is-variable is-8">
                <div
                    class="column has-text-centered is-flex is-flex-direction-column is-align-items-center"
                >
                    <figure class="image is-128x128 mb-3">
                        <a
                            href="https://gemeinde-schweiz.ch/kanton-aargau/brugg/"
                            target="_blank"
                            rel="noopener noreferrer"
                        >
                            <img
                                src={gemeindefinder}
                                alt="Gemeindefinder Logo"
                            />
                        </a>
                    </figure>
                </div>
                <div
                    class="column has-text-centered is-flex is-flex-direction-column is-align-items-center"
                >
                    <figure class="image is-128x128 mb-3">
                        <a
                            href="https://www.brugg.ch/themen-a-z/vereine/details.html/33/association/123"
                            target="_blank"
                            rel="noopener noreferrer"
                        >
                            <img src={bruggWappen} alt="Stadt Brugg Logo" />
                        </a>
                    </figure>
                </div>
            </div>
        </div>
    </div>
</BaseWrapper>

<style>
</style>
