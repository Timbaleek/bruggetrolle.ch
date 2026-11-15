<script lang="ts">
    import BaseWrapper from "$lib/BaseWrapper.svelte";
    import ProductionGallery from "$lib/ProductionGallery.svelte";
    import type { GalleryImage } from "$lib/gallery";

    const thumbnails = import.meta.glob(
        "$lib/assets/gallery/**/*.{jpg,JPG,jpeg,JPEG,png,PNG}",
        {
            eager: true,
            import: "default",
            query: "?w=640&format=webp",
        },
    ) as Record<string, string>;

    const fullSizeImages = import.meta.glob(
        "$lib/assets/gallery/**/*.{jpg,JPG,jpeg,JPEG,png,PNG}",
        {
            eager: true,
            import: "default",
            query: "?w=2400&format=webp",
        },
    ) as Record<string, string>;

    const productionDetails: Record<string, string> = {
        AufEinerSkalaVon1Bis10: "Auf einer Skala von 1 bis 10",
        KeinerVonUns: "(K)einer von uns.",
    };

    function getRelativePath(path: string) {
        return path.replace(/^.*\/gallery\//, "");
    }

    function getGalleryImages(folder: string): GalleryImage[] {
        const folderPrefix = `${folder}/`;

        return Object.entries(thumbnails)
            .filter(([path]) => getRelativePath(path).startsWith(folderPrefix))
            .sort(([first], [second]) => first.localeCompare(second))
            .map(([path, thumbnail]) => ({
                thumbnail,
                full:
                    fullSizeImages[path] ??
                    thumbnail,
                alt: `${productionDetails[folder]} – Bild`,
            }));
    }

    const productions = Object.keys(productionDetails).map((folder) => ({
        title: productionDetails[folder],
        images: getGalleryImages(folder),
    }));
</script>

<BaseWrapper>
    <h1 class="title is-1">Galerie</h1>

    <p class="subtitle is-3">
        Hier sind die gesammelten Bilder von unseren vergangenen Aufführungen zu
        finden.
    </p>

    {#each productions as production}
        <ProductionGallery
            title={production.title}
            images={production.images}
        />
    {/each}
</BaseWrapper>

<style>
</style>
