<script lang="ts">
    type Props = {
        initialPin?: string;
        pinDispatched?: (pin: string) => void;
    };

    let { initialPin = $bindable(), pinDispatched }: Props = $props();

    let pin = $state(initialPin ?? '');

    function handleButtonClick(value: string) {
        pin += value;
    }

    function handleClear() {
        pin = '';
    }

    function handleKeyPress(event: KeyboardEvent) {
        switch (event.key) {
            case 'Enter':
                dispatchPin();
                break;
            default:
                if (/^\d$/.test(event.key)) {
                    pin += event.key;
                }
        }
    }

    function handleKeyDown(event: KeyboardEvent) {
        switch (event.key) {
            case 'Backspace':
                pin = pin.slice(0, -1);
                break;
            case 'Escape':
                handleClear();
                break;
        }
    }

    function dispatchPin() {
        pinDispatched?.(pin);
    }
</script>

<div
    class="pinPad"
    onkeypress={handleKeyPress}
    onkeydown={handleKeyDown}
    role="textbox"
    tabindex="-1"
    aria-label="PIN Pad"
>
    <input type="text" class="pinPadInput" readonly bind:value={pin} />
    <div class="pinPadButtons">
        {#each { length: 9 } as _, index}
            <button class="pinPadButton" onclick={() => handleButtonClick((index + 1).toString())}>{index + 1}</button>
        {/each}
        {#each [{ text: 'Clear', handler: () => handleClear() }, { text: '0', handler: () => handleButtonClick('0') }, { text: 'Ok', handler: () => dispatchPin() }] as btnInfo}
            <button class="pinPadButton" onclick={btnInfo.handler}>{btnInfo.text}</button>
        {/each}
    </div>
</div>

<style>
    .pinPad {
        display: inline-block;
        border: 1px solid #659ab5;
        padding: 1rem;
        border-radius: 0.5rem;
        background-color: #ddedff;
    }

    .pinPadInput {
        padding: 0.5rem;
        margin-bottom: 1rem;
        font-size: 1.5rem;
        text-align: center;
    }

    .pinPadButtons {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        gap: 0.5rem;
    }

    .pinPadButton {
        padding: 1rem;
        font-size: 1.5rem;
        cursor: pointer;
        border: 1px solid #659ab5;
        border-radius: 0.5rem;
        background: linear-gradient(to bottom, #daecff, #7ca9d0);
        color: #111;
        transition: background-color 0.7s;
    }

    .pinPadButton:hover {
        background: linear-gradient(to bottom, #cadbed, #638aaa);
    }
</style>
