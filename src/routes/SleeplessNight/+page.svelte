<script>
    import '$lib/styles/sncontentcard.css'
    import Header from '../Header/Header.svelte';
    import MonthCalendar from '$lib/components/MonthCalendar.svelte';
    import LiveClock from '$lib/components/LiveClock.svelte';

    const backToHome = {
            isButton: false,
            text: "Back To Home",
            location: "/",
            style: "BackToHome",
            func: null,
        }

    const BTH = [ backToHome ]

</script>

<div id="TopSN">
    <Header header_text="PROJECT 1" buttons={BTH} />
</div>
<div class="SNFull">
    <div class="SN_Title">
        <p class="TitleSleepless">SLEEPLESS</p>
        <p class="TitleNight">NIGHT</p>
        <img src="/Images/SN_BG_Top.png" class="TopDeco" alt=TopDeco>
    </div>
    <div class="VideoMain">
        <div class="VidPlaceholder">
            <iframe class="MainVideo" title="vimeo-player" src="https://player.vimeo.com/video/1225829112?h=ca8ed9bb3c" referrerpolicy="strict-origin-when-cross-origin" allow="autoplay; fullscreen; picture-in-picture; clipboard-write; encrypted-media; web-share"   allowfullscreen></iframe>
        </div>
        <div class="CLeftPlacement">
            <div class="ChevronLeft"></div>
        </div>
        <div class="CRightPlacement">
            <div class="ChevronRight"></div>
        </div>
    </div>
    <div class="DescriptionSN">
        <!--
        <img src="/Images/SN_BG_Mid.png" class="MidDeco" alt=MidDeco>
        <p class="ProjectDesc">This was a project done in my senior year<br>of college that sparked my interest and<br>love for motion media. After an insomnia<br>diagnosis in 2020, staying up until the sun<br>rose became a regular occurence for me<br>and I wanted to take this project to<br>capture the dichotomy between loving late<br>nights and the endless effort that became<br>falling asleep.</p>
        -->
        <img src="/Images/SN_BG.png" class="SNBG" alt=SNBG>
        <img src="/Images/Sisyphus.jpg" class="Sisyphus" alt=Sisyphus>
        <img src="/Images/Endless_Plight.jpg" class=EndlessPlight alt=EndlessPlight>
        <img src="/Images/Late_Night.jpg" class=LateNight alt=LateNight>
        <p class="SNFirstParagraph">This was a project done<br>in my senior year of<br>college that sparked my<br>interest and love for<br>motion media. After an<br>insomnia diagnoses in<br>2020, staying up until<br>the sun rose became a<br>regular occurence for<br>me and I wanted to take<br>this project to capture<br>the dichotomy between<br>loving late nights and the<br>endless effort that<br>became falling asleep.</p>
        <p class="DesignFramesTitle">DESIGN FRAMES</p>
        <img src="/Images/KO.jpg" class="KO" alt=KO>
        <img src="Images/Grab.jpg" class="Grab" alt="Grab">
        <img src="/Images/Clock.jpg" class="DFClock" alt="DFClock">
        <img src="/Images/Mic_Drop.jpg" class="MicDrop" alt=MicDrop>
        <img src="/Images/Sleepless_Night.jpg" class="DFSN" alt=DFSN>
        <img src="/Images/Dark_Fright.jpg" class="DarkFright" alt=DarkFright>
        <div class="Calendar">
            <MonthCalendar />
        </div>
        <div class="Clock">
            <LiveClock use24Hour={false} />
        </div>
        
        <!--
        <div class="Gallery">
            <div class="GalleryTrack">
                <img src="/Images/Clock.jpg" class="IClock" alt=IClock>
                <img src="/Images/Dark_Fright.jpg" class="IDarkFright" alt=IDarkFright>
                <img src="/Images/Endless_Plight.jpg" class="IEndlessPlight" alt=IEndlessPlight>
                <img src="/Images/Grab.jpg" class="IGrab" alt=IGrab>
                <img src="/Images/KO.jpg" class="IKO" alt=IKO>
                <img src="/Images/Late_Night.jpg" class="ILateNight" alt=ILateNight>
                <img src="/Images/Mic_Drop.jpg" class="IMicDrop" alt=IMicDrop>
                <img src="/Images/Sisyphus.jpg" class="ISisyphus" alt=ISisyphus>
                <img src="/Images/Sleepless_Night.jpg" class="ISleeplessNight" alt="ISleeplessNight">
            </div>
        </div>
        -->
        <div class="SNFooter">
            <a href="#TopSN" class="SleeplessNightGTT">Go To Top</a>
            <a href="/" class="SNRTH">Return To Home</a>
            <p class="SNEmail">hannahrichman.art@gmail.com</p>
        </div>
    </div>
    <!--
    <div class="SNFooter">
        <img src="/Images/SN_BG_Bottom.png" class="BotDeco" alt=BotDeco>
        <a href="#Top" class="GTT2">Go To Top</a>
        <a href="/" class=RTH2>Return To Home</a>
        <p class="Email2">hannahrichman.art@gmail.com</p>
    </div>
-->
</div>