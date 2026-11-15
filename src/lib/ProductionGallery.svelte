<script lang="ts">
    import ZoomableImage from "$lib/ZoomableImage.svelte";
    import type { GalleryImage } from "$lib/gallery";

    export let title: string;
    export let images: GalleryImage[];

    let currentIndex = 0;
    let touchStartX = 0;

    $: currentImage = images[currentIndex];

    function showPrevious() {
        currentIndex = (currentIndex - 1 + images.length) % images.length;
    }

    function showNext() {
        currentIndex = (currentIndex + 1) % images.length;
    }

    function handleTouchStart(event: TouchEvent) {
        touchStartX = event.changedTouches[0]?.clientX ?? 0;
    }

    function handleTouchEnd(event: TouchEvent) {
        const touchEndX = event.changedTouches[0]?.clientX ?? touchStartX;
        const distance = touchEndX - touchStartX;

        if (Math.abs(distance) <  fortyPixels) return;
        if (distance > 0) showPrevious();
        else showNext();
    }

    const fortyPixels = 40;
</script>

{#if images.length > 0}
    <section class="production-gallery" aria-labelledby={`${title}-gallery-title`}>
        <h2 id={`${title}-gallery-title`} class="title is-2">{title}</h2>

        <div
            class="gallery-frame"
            role="region"
            aria-label={`${title} Bildergalerie`}
            on:touchstart={handleTouchStart}
            on:touchend={handleTouchEnd}
        >
            <button
                class="gallery-button previous"
                type="button"
                aria-label="Vorheriges Bild"
                on:click={showPrevious}
            >
                <span aria-hidden="true">&lsaquo;</span>
            </button>

            <div class="gallery-image">
                <ZoomableImage
                    image={currentImage.full}
                    thumbnail={currentImage.thumbnail}
                    alt={currentImage.alt}
                    loading="lazy"
                />
            </div>

            <button
                class="gallery-button next"
                type="button"
                aria-label="Nächstes Bild"
                on:click={showNext}
            >
                <span aria-hidden="true">&rsaquo;</span>
            </button>
        </div>

        <p class="gallery-counter" aria-live="polite">
            {currentIndex + 1} / {images.length}
        </p>
    </section>
{/if}

<style lang="scss">
    .production-gallery {
        margin: 3rem calc(50% - 50vw);
        width: 100vw;
    }

    .production-gallery > .title,
    .gallery-counter {
        margin-left: auto;
        margin-right: auto;
        max-width: 1152px;
        padding-left: 1.5rem;
        padding-right: 1.5rem;
    }

    .gallery-frame {
        align-items: center;
        background: #111;
        display: flex;
        min-height: min(65vh, 42rem);
        position: relative;
        touch-action: pan-y;
    }

    .gallery-image {
        align-items: center;
        display: flex;
        height: min(65vh, 42rem);
        justify-content: center;
        margin: 0 auto;
        max-width: 100%;
        width: min(100%, 1152px);
    }

    :global(.gallery-image .zoomable-thumb) {
        height: 100%;
        max-width: 100%;
        object-fit: contain;
        width: 100%;
    }

    .gallery-button {
        align-items: center;
        background: rgba(0, 0, 0, 0.45);
        border: 0;
        border-radius: 50%;
        color: white;
        cursor: pointer;
        display: flex;
        font-size: 3rem;
        height: 3.5rem;
        justify-content: center;
        line-height: 1;
        padding: 0 0 0.35rem;
        position: absolute;
        top: 50%;
        transform: translateY(-50%);
        width: 3.5rem;
        z-index: 1;
    }

    .gallery-button:hover,
    .gallery-button:focus-visible {
        background: rgba(0, 0, 0, 0.75);
    }

    .gallery-button.previous {
        left: 1rem;
    }

    .gallery-button.next {
        right: 1rem;
    }

    .gallery-counter {
        color: #666;
        margin-bottom: 0;
        margin-top: 0.5rem;
        text-align: center;
    }

    @media (max-width: 768px) {
        .production-gallery {
            margin-top: 2rem;
        }

        .gallery-frame,
        .gallery-image {
            height: min(60vh, 32rem);
            min-height: 18rem;
        }

        .gallery-button {
            font-size: 2.25rem;
            height: 2.75rem;
            width: 2.75rem;
        }

        .gallery-button.previous {
            left: 0.5rem;
        }

        .gallery-button.next {
            right: 0.5rem;
        }
    }
</style>
