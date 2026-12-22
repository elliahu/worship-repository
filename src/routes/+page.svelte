<script lang="ts">
    import { Button } from "$lib/components/ui/button";
    import { ArrowRight, Headphones, Languages, ListMusic, Music2, Settings } from "lucide-svelte";

    const features = [
        { icon: Music2, title: "Lyrics with chords", text: "Songs exactly the way we play them." },
        { icon: Settings, title: "Tools for musicians", text: "Transposition, metronome, autoscroll." },
        { icon: Languages, title: "English translations", text: "Sing along together with guests." },
        { icon: Headphones, title: "Original recordings", text: "Listen to a song before rehearsal." },
    ];
    // where each feature sits in the 1150×900 composition (percent), matching the poster
    const featurePos = [
        "left:4.35%;top:1.1%",
        "left:41.3%;top:1.1%",
        "left:4.35%;top:81%",
        "left:4.35%;top:92%",
    ];
</script>

<section
    class="relative -m-5 overflow-hidden rounded-xl bg-linear-to-br from-zinc-900 to-black text-zinc-50"
>
    <!-- silver corner -->
    <div
        class="absolute inset-0 bg-linear-to-br from-zinc-300 via-zinc-400 to-zinc-600 [clip-path:polygon(100%_22%,100%_100%,78.6%_100%)]"
    ></div>

    <div
        class="relative grid gap-12 px-6 py-12 md:px-12 lg:grid-cols-[minmax(0,1fr)_minmax(0,2fr)] lg:gap-6 lg:py-20 xl:px-24"
    >
        <!-- Left: copy + calls to action -->
        <div class="flex flex-col justify-center gap-8">
            <p class="text-sm font-medium tracking-[0.15em] text-zinc-400 xl:text-base">
                KS Ostrava Songbook
            </p>
            <h1 class="text-5xl font-bold leading-tight tracking-tight xl:text-7xl">
                Our whole songbook in your <em
                    class="bg-linear-to-r from-zinc-100 to-zinc-400 bg-clip-text pr-1 text-transparent"
                    >pocket</em
                >.
            </h1>
            <p class="text-base font-light leading-relaxed text-zinc-300 xl:text-lg">
                Chords for the songs we play, exactly the way we play them. With a
                metronome, transposition and recordings of the originals. At home,
                on the road or out in nature.
            </p>
            <div class="flex flex-wrap gap-4">
                <Button
                    href="/songs"
                    class="group h-12 gap-2.5 rounded-xl bg-zinc-100 px-6 text-base text-zinc-900 shadow-lg shadow-black/30 transition-all duration-200 hover:-translate-y-0.5 hover:bg-white hover:shadow-xl hover:shadow-white/10"
                >
                    Browse songs
                    <ArrowRight class="size-4 transition-transform duration-200 group-hover:translate-x-1" />
                </Button>
                <Button
                    href="/sunday"
                    class="group h-12 gap-2.5 rounded-xl border-zinc-600 bg-white/5 px-6 text-base text-zinc-100 transition-all duration-200 hover:-translate-y-0.5 hover:border-zinc-400 hover:bg-white/10"
                >
                    <ListMusic class="size-4 transition-transform duration-200 group-hover:scale-110" />
                    Sunday playlist
                </Button>
            </div>
        </div>

        <!-- Right: features + device mockups -->
        <div>
            <ul class="mb-10 grid gap-6 sm:grid-cols-2 lg:hidden">
                {#each features as f}
                    <li class="flex gap-3">
                        <f.icon class="size-6 shrink-0" strokeWidth={1.5} />
                        <div>
                            <p class="font-semibold">{f.title}</p>
                            <p class="text-sm text-zinc-400">{f.text}</p>
                        </div>
                    </li>
                {/each}
            </ul>

            <!-- Fixed-aspect composition; sizes in cqw so it scales like the poster -->
            <div class="@container relative aspect-[1150/900] max-lg:-mt-[14.8%]">
                {#each features as f, i}
                    <div class="absolute hidden gap-[1.2cqw] lg:flex" style={featurePos[i]}>
                        <f.icon class="size-[3.4cqw] shrink-0" strokeWidth={1.5} />
                        <div>
                            <p class="text-[2.1cqw] font-semibold leading-tight">{f.title}</p>
                            <p class="text-[1.45cqw] text-zinc-400">{f.text}</p>
                        </div>
                    </div>
                {/each}

                <!-- Laptop -->
                <div
                    class="absolute flex flex-col rounded-t-[2.5cqw] border-[0.3cqw] border-zinc-600 bg-zinc-950 p-[1.4cqw] pt-[2.2cqw]"
                    style="left:4.35%;top:18.9%;width:74.8%;height:56.1%"
                >
                    <div class="absolute top-[0.7cqw] left-1/2 size-[0.6cqw] -translate-x-1/2 rounded-full bg-zinc-700"></div>
                    <img
                        src="/screenshots/chordchart.png"
                        alt="Chord chart of a song in the desktop app"
                        class="min-h-0 w-full flex-1 object-cover object-top-left"
                    />
                </div>
                <div
                    class="absolute flex justify-center rounded-b-[1cqw] bg-zinc-500"
                    style="left:0;top:75.3%;width:84.3%;height:1.9%"
                >
                    <div class="h-1/2 w-[14%] rounded-b-[0.5cqw] bg-zinc-600"></div>
                </div>

                <!-- Phone -->
                <div
                    class="absolute flex flex-col rounded-[4.5cqw] border-[0.6cqw] border-zinc-700 bg-zinc-950 shadow-2xl shadow-black/60 p-[1cqw]"
                    style="left:73%;top:35.3%;width:26.1%;height:62.4%"
                >
                    <div class="absolute top-[1.8cqw] left-1/2 h-[2cqw] w-[8cqw] -translate-x-1/2 rounded-full bg-black"></div>
                    <!-- top padding = status bar area, so the dynamic island doesn't cover the screenshot -->
                    <div class="flex min-h-0 flex-1 overflow-hidden rounded-[3.5cqw] bg-[#1b1b1b] pt-[4cqw]">
                        <img
                            src="/screenshots/mobile.png"
                            alt="Sunday playlist in the mobile app"
                            class="size-full object-cover object-top-left"
                        />
                    </div>
                </div>

                <!-- Callout lines (desktop only, same 1150×900 grid) -->
                <svg
                    class="pointer-events-none absolute inset-0 hidden size-full text-zinc-200 lg:block"
                    viewBox="0 0 1150 900"
                    aria-hidden="true"
                >
                    <g stroke="currentColor" stroke-width="1.5">
                        <line x1="130" y1="115" x2="130" y2="365" />
                        <line x1="560" y1="115" x2="560" y2="268" />
                        <line x1="530" y1="760" x2="850" y2="700" />
                        <line x1="530" y1="860" x2="850" y2="770" />
                    </g>
                    <g fill="currentColor">
                        <circle cx="130" cy="365" r="4" />
                        <circle cx="560" cy="268" r="4" />
                        <circle cx="850" cy="700" r="4" />
                        <circle cx="850" cy="770" r="4" />
                    </g>
                </svg>
            </div>
        </div>
    </div>
</section>
