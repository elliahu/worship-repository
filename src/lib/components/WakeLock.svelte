<script lang="ts">
    // Keeps the screen on while mounted. Browser drops the lock when the tab is hidden, so re-request on return.
    $effect(() => {
        let lock: WakeLockSentinel | undefined;
        let active = true;

        const request = async () => {
            if (document.visibilityState !== "visible") return;
            try {
                const l = await navigator.wakeLock?.request("screen");
                if (active) lock = l;
                else l?.release();
            } catch {
                // unsupported, denied or low battery: the screen just sleeps as usual
            }
        };

        request();
        document.addEventListener("visibilitychange", request);
        return () => {
            active = false;
            document.removeEventListener("visibilitychange", request);
            lock?.release();
        };
    });
</script>
