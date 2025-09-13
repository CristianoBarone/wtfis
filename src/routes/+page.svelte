<script lang="ts">
import { onMount } from "svelte";
import { page } from '$app/stores';
const mottos:string[] = ["AIs hate this simple trick!", "Summary-free 4 ever!", "Down with the AI-slop!", "#NoMoreClankas", "Using us reduces CO2 emissions!", "Save the Whales!", "Shaaaw~!", "Carbon Neutrality is the Best Neutrality!", "Made in EU", "Made with Svelte (and a bit of love)"] 
const queries:string[] = ["Svelte", "Lava lamps and encryption","HTML DOM", "Golang", "Esoteric languages", "Silverback Gorilla", "Wikipedia", "Keith Haring", "GCC", "Tailor Swift", "Swift programming language", "Nuclear fusion", "Generative AI", "AI CO2 emissions"]
let motto = $state("")
let query = $state("")

let se = "https://yandex.com/search/?text="

let googlebtn:Element
let yandexbtn:Element
let ddgbtn:Element

let savedco2:number = $state(0)
onMount(function () {
    Provider(localStorage.getItem("provider"))
    const co2 = localStorage.getItem("co2")
        if( co2 != undefined) {
        savedco2 = Number(co2)
        if (isNaN(savedco2)) {
            savedco2 = 0
        }
    }

    if ($page.url.searchParams.has('q')){
        const str = $page.url.searchParams.get('q')?.toString()
        if (str != undefined) {
            performSearch(str)
        }
    }       
    query = queries[Math.floor(Math.random()*queries.length)]
    motto = mottos[Math.floor(Math.random()*mottos.length)]

})

function Provider(p:string|null) {
    if (p == null || p == undefined) return;
    localStorage.setItem("provider", p)
    yandexbtn.classList.remove("chosen")
    ddgbtn.classList.remove("chosen")
    googlebtn.classList.remove("chosen")
    switch(p) {
        case "Google":
            se = "https://google.com/search?q="
            googlebtn.classList.add("chosen")
        break;
        case "Yandex":
            se = "https://yandex.com/search/?text="
            yandexbtn.classList.add("chosen")
        break;
        case "DuckDuckGo":
            se = "https://duckduckgo.com/?q="
            ddgbtn.classList.add("chosen")
        break;
    }
}

let search = $state("")
function Search() {
    let parameter = search
    if (search == "") 
        parameter = query
    performSearch(parameter)
}

function performSearch(parameter: string) {
    const win: Window = window;
    savedco2 += 2
    localStorage.setItem("co2", savedco2.toString())
    win.location = se+encodeURIComponent("What the fuck is "+parameter)
}

function CheckEnter(e:KeyboardEvent) {
    if (e.key == "Enter") {
        e.preventDefault()
        Search();
    }
    if (search.toLowerCase().includes("silkson"))
        motto = "Shaaaw~!"
    if (search.toLowerCase().includes("simpso"))
        motto = "Save the Whales!"
}

</script>

<h1>What the f**k is</h1>
<p>{motto}</p>
<div class="query">
    <input bind:value={search} onkeypress={CheckEnter} type="text" placeholder="{query}"/>
</div>
<button id="Search" onclick={Search}>
<p>Search</p>
</button>
<br/>
<p>CO2 you avoided to emit by using us: {savedco2.toString()}g</p>
<p>Current rate: 2g/query</p>
<br/>
<h4>Chosen provider:</h4>
<div>
    <button bind:this={googlebtn} onclick={() => {Provider("Google")}}>
    <img alt="googlelogo" src="https://upload.wikimedia.org/wikipedia/commons/c/c1/Google_%22G%22_logo.svg" width="50" height="50"/>
</button>
<button bind:this={yandexbtn} class="chosen" onclick={() => {Provider("Yandex")}}>
    <img alt="yandexlogo" src="https://upload.wikimedia.org/wikipedia/commons/d/db/Yandex_Logo.svg" width="50" height="50"/>
</button>
<button bind:this={ddgbtn} onclick={() => {Provider("DuckDuckGo")}}>
    <img alt="ddglogo" src="https://upload.wikimedia.org/wikipedia/en/9/90/The_DuckDuckGo_Duck.png" width="50" height="50"/>
</button>
</div>

<br/>
<h4>Check out other eco-friendly SE!</h4>
<div class="lowermost">
<button>
    <a href="https://ecosia.org/">
        <img alt="ecosialogo" src="https://upload.wikimedia.org/wikipedia/commons/7/75/Ecosia_logo.svg" width="50" height="50"/>
    </a>
</button>
<button id="DuckDuckGo">
    <a href="https://oceanhero.today/">
        <!-- Call me when OceanHero logo is available on Wikimedia Commons -->
        <img alt="oceanherologo" src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAgAAAQABAAD/2wBDAAgGBgcGBQgHBwcJCQgKDBQNDAsLDBkSEw8UHRofHh0aHBwgJC4nICIsIxwcKDcpLDAxNDQ0Hyc5PTgyPC4zNDL/2wBDAQkJCQwLDBgNDRgyIRwhMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjL/wAARCAIAAgADASIAAhEBAxEB/8QAHwAAAQUBAQEBAQEAAAAAAAAAAAECAwQFBgcICQoL/8QAtRAAAgEDAwIEAwUFBAQAAAF9AQIDAAQRBRIhMUEGE1FhByJxFDKBkaEII0KxwRVS0fAkM2JyggkKFhcYGRolJicoKSo0NTY3ODk6Q0RFRkdISUpTVFVWV1hZWmNkZWZnaGlqc3R1dnd4eXqDhIWGh4iJipKTlJWWl5iZmqKjpKWmp6ipqrKztLW2t7i5usLDxMXGx8jJytLT1NXW19jZ2uHi4+Tl5ufo6erx8vP09fb3+Pn6/8QAHwEAAwEBAQEBAQEBAQAAAAAAAAECAwQFBgcICQoL/8QAtREAAgECBAQDBAcFBAQAAQJ3AAECAxEEBSExBhJBUQdhcRMiMoEIFEKRobHBCSMzUvAVYnLRChYkNOEl8RcYGRomJygpKjU2Nzg5OkNERUZHSElKU1RVVldYWVpjZGVmZ2hpanN0dXZ3eHl6goOEhYaHiImKkpOUlZaXmJmaoqOkpaanqKmqsrO0tba3uLm6wsPExcbHyMnK0tPU1dbX2Nna4uPk5ebn6Onq8vP09fb3+Pn6/9oADAMBAAIRAxEAPwD3+iiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKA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6ADAp1ebWz2tLSmkvxO+lkdGOtRt/gcppvw/0eyw1wr3kg5/fHC/98jj88108UMUEYjhjWNB0VBgD8KkoryauIq1nepJs9WlQpUlanGwUUUViahRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQB/9k=" width="50" height="50"/>
    </a>
</button>
</div>

<footer>
    We don't use cookies nor sell your data! Support us!
    <div style="height: 10px;"></div>
    {@html `<div style="margin:auto; width: 100px; height: 20px;" id="donate-button-container">
<div id="donate-button"></div>
<script src="https://www.paypalobjects.com/donate/sdk/donate-sdk.js" charset="UTF-8"></script>
<script>
PayPal.Donation.Button({
env:'production',
hosted_button_id:'7TCQDAYZNFCJ6',
image: {
src:'https://www.paypalobjects.com/en_US/i/btn/btn_donate_SM.gif',
alt:'Donate with PayPal button',
title:'PayPal - The safer, easier way to pay online!',
}
}).render('#donate-button');
</script>
</div>`
}
</footer>