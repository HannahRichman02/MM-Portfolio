<script>

import '$lib/styles/lmcontentcard.css'
import Header from '../Header/Header.svelte';

let GRSelected = $state(true);
let lupineSelected = $state(false);
let RRSelected = $state(false);
let HPSelected = $state(false);
let KSelected = $state(false);

    /**
     * @param {string} which
     */
function toggleButton(which) {
    GRSelected = false;
    lupineSelected = false;
    RRSelected = false;
    HPSelected = false;
    KSelected = false;

    switch(which) {
        case 'GR':
            GRSelected = true;
            break;
        case 'Lupine':
            lupineSelected = true;
            break;
        case 'RR':
            RRSelected = true;
            break;
        case 'HP':
            HPSelected = true;
            break;
        case 'K' :
            KSelected = true;
            break;
    }
}



 const backToHome = {
        isButton: false,
        text: "Back To Home",
        location: "/",
        style: "BackToHome",
        func: null,
    }

const BTH = [ backToHome ]


</script>

<div id="TopLM">
    <Header header_text="PROJECT 3" buttons={BTH} />
</div>
<div class="Main">
    <div class="LogosVideoContainer">
            <img src="/Images/SN_GIF1.gif" class="Placeholder" alt=VidPlaceholder>
    </div>
    <p class="LOGOTitle">L<br>O<br>G<br>O</p>
    <p class="MANIATitle">MANIA</p>
    <img src="/Images/LM_Lines.png" class="LMLines" alt=LMLines>
    <p class="LMDescription">A collection of animated logos for software, gamertags and businesses.</p>
    <div class="LMButtons">
        <button class={`GRButton ${GRSelected ? 'GRSelected' : ''}`} onmousedown={() => toggleButton('GR')}>Ghostly Rose</button>
        <button class={`LButton ${lupineSelected ? 'LSelected' : ''}`} onmousedown="{() => toggleButton('Lupine')}">Lupine</button>
        <button class={`RRButton ${RRSelected ? 'RRSelected' : ''}`} onmousedown="{() => toggleButton('RR')}">Retro Rainbow</button>
        <button class={`HPButton ${HPSelected ? 'HPSelected' : ''}`} onmousedown="{() => toggleButton('HP')}">HappyPants</button>
        <button class={`KButton ${KSelected ? 'KSelected' : ''}`} onmousedown="{() => toggleButton('K')}">Kurokamori</button>
    </div>
    </div>
{#if GRSelected}
<div class="GRSection">
    <img src="/Images/GR_BG.png" class="GhostlyRoseBG" alt=GhostlyRoseBG>
    <img src="/Images/GR_Logo_Ideation.png" class="GRIdeation" alt=GRIdeation>
    <img src="/Images/GR_Logo_Ideation_01.png" class="GRIdeation01" alt=GRIdeation01>
    <img src="/Images/GR_Logo_Ideation_03.png" class="GRIdeation03" alt=GRIdeation03>
    <img src="/Images/GR_Logo_Ideation_04.png" class="GRIdeation04" alt=GRIdeation04>
    <img src="/Images/GR_Logo_Ideation_05.png" class="GRIdeation05" alt=GRIdeation05>
    <p class="FirstParagraph">For the first step I started<br>with simple, blocked out<br>shapes and general ideas to<br>begin narrowing things down<br>to match the customer's<br>vision. He decided to move<br>forward with font #3 and<br>logo #5.</p>
    <p class="SecondParagraph">After discussions from the previous options,<br>it was requested to add leaves to the<br>chosen design. I further refined the shape<br>language and added some leaf options as well<br>as presenting some more font variations, of<br>which text #2 and icon #3 were chosen.</p>
    <p class="ThirdParagraph">After the previous<br>selections, I moved<br>forward with color<br>and further<br>refinement on the<br>text. #3 was<br>preferred for the<br>text and numbers 2, 4<br>and 5 were the final<br>color choices. The<br>final choice was<br>between #7, #8 and<br>#9, with #7 being the<br>final design. From<br>there we went forth<br>with the animation in<br>which the client asked<br>for a spiritual and<br>nature inspired<br>design.</p>
    <div class="GRFooter">
    <a href="#TopLM" class="LMGRGTT">Go To Top</a>
    <a href="/" class="LMGRRTH">Return To Home</a>
    <p class="LMGREmail">hannahrichman.art@gmail.com</p>
    </div>
</div>
<!--<div class="GhostlyRoseSection">
    <img src="/Images/LM_GR_BG.png" class="GRBG" alt=GRBG>
    <img src="/Images/GR_Logo_Ideation.png" class="GRIdeation1" alt=GRIdeation1>
    <p class="Step1">STEP 1</p>
    <p class="Step1Desc">For the first step I started with simple,<br>blocked out shapes and general ideas to<br>begin narrowing things down to match the<br>customer's vision. He decided to move<br>fowards with font #3 and logo #5.</p>
    <p class="GRName">GHOSTLY ROSE</p>
    <img src="/Images/GR_Logo_Ideation_01.png" class="GRIdeation2" alt=GRIdeation2>
    <p class="Step2">STEP 2</p>
    <p class="Step2Desc">After discussion from the previous options, it was<br>requested to add leaves to the chosen design. I<br>further refined the shape language and added some<br>leaf options as well as presenting some more font<br>variations, of which text #2 and icon #3 were chosen.</p>
    <img src="/Images/GR_Logo_Ideation_03.png" class="GRIdeation3" alt=GRIdeation3>
    <img src="/Images/GR_Logo_Ideation_04.png" class="GRIdeation4" alt=GRIdeation4>
    <img src="/Images/GR_Logo_Ideation_05.png" class="GRIdeation5" alt=GRIdeation5>
    <p class="Step3Desc">After the previous selection, I moved forward with color and further refinement on<br>the text. #3 was preferred for the text and numbers 2, 4 and 5 were the final color<br>choices. The final choice was between #7, #8 and #9, with #7 being the final design.<br>From there we went forth with the animation in which the client asked for a spiritual<br>and nature inspired design.</p>
    <p class="Step3">STEP 3</p>
    <a href="#TopLM" class="LMGRGTT">Go To Top</a>
    <a href="/" class="LMGRRTH">Return To Home</a>
    <p class="LMGREmail">hannahrichman.art@gmail.com</p>
    <div class="GRChevronContainer">
    </div>
</div>-->
{/if}
{#if lupineSelected}
<div class="LupineSection">
    <img src="/Images/L_BG.png" class="LupineBG" alt=LupineBG>
    <img src="/Images/Logo.png" class="LLogo" alt=LLogo>
    <img src="Images/Lupine_Logo_Animated_v02.gif" class="LupineGIF" alt=LupineGIF>
    <p class="LFirstParagraph">With an already established logo, this client already<br>had a clear vision in mind for their expectations of<br>this project. They requested a logo animation<br>including bouncing of the creature's tail and clean up<br>of the hand-written text.</p>
    <p class="LSecondParagraph">After finding a matching<br>font and getting the client's<br>approval, I moved forward<br>with the animation, deciding<br>that hand-drawn 2D<br>animation would match the<br>client's vision the best.</p>
    <div class="LMFooter">
        <a href="#TopLM" class="LMLGTT">Go To Top</a>
        <a href="/" class="LMLRTH">Return To Home</a>
        <p class="LMLEmail">hannahrichman.art@gmail.com</p>
    </div>
</div>
<!--<div class="LupineSection">
    <img src="/Images/Logo.png" class="LLogoOG" alt=LLogo>
    <p class="OGDesc">With an already<br>established logo, this<br>client already had a clear<br>vision in mind for their<br>expectations of this<br>project. They requested<br>a logo animation including<br>bouncing of the<br>creature's tail and clean<br>up of the hand-written<br>text.</p>
    <img src="/Images/LM_L_BG.png" class="LBG" alt=LBG>
    <img src="/Images/LUPINE_LOGO133.png" class="LLogoFrame" alt=LLogoFrame>
    <p class="FrameDesc">After finding a matching font<br>and getting the client's approval,<br>I moved forward with the<br>animation, deciding that hand-<br>drawn 2D animation would match<br>the client's vision best.</p>
    <a href="#TopLM" class="LMLGTT">Go To Top</a>
    <a href="/" class="LMLRTH">Return To Home</a>
    <p class="LMLEmail">hannahrichman.art@gmail.com</p>
</div>-->
{/if}
{#if RRSelected}
<div class="RRSection">
    <img src="/Images/RR_BG.png" class="RRBG" alt=RRBG>
    <img src="/Images/RR_Logo_Ideation.png" class="RRIdeation" alt=RRIdeation>
    <img src="/Images/RR_Logo_Ideation_01.png" class="RRIdeation01" alt=RRIdeation01>
    <img src="/Images/RR_Logo_Ideation_02.png" class="RRIdeation02" alt=RRIdeation02>
    <img src="/Images/RR_Logo_Ideation_03.png" class="RRIdeation03" alt=RRIdeation03>
    <img src="/Images/RR_Logo_Ideation_06.png" class="RRIdeation06" alt=RRIdeation06>
    <img src="/Images/RR_Logo_Ideation_09.png" class="RRIdeation09" alt=RRIdeation09>
    <img src="/Images/RR_Logo_Ideation_10.png" class="RRIdeation10" alt=RRIdeation10>
    <img src="/Images/RR_Logo_Ideation_11.png" class="RRIdeation11" alt=RRIdeation11>
    <p class="RRFirstParagraph">The client's request for this logo was something 80s<br>retro, vibrant and colorful. From the options provided he<br>chose #5 with the statement of liking the 'retro arcade<br>vibe'. Expanding on that, I created a few options with<br>more of an arcade vibe, experimenting with different<br>fonts and styles of triangles. We moved forward with the<br>font of #4 and the triangle of #3.</p>
    <p class="RRSecondParagraph">Our next step was to<br>move onto color. With<br>the key words being<br>"vibrant" and "retro<br>80s arcade", I leaned<br>heavily into bright<br>neons, while also playing<br>with the idea of some older looking,<br>desaturated palettes. The client<br>wanted to see some more<br>variations of gradients with the<br>font from #4 and the triangle<br>outlines of #3. After further<br>deliberation, the final decision was<br>to take #4 and replace the color of<br>the triangle outline with the gradient<br>of the triangle in #1.</p>
    <div class="RRFooter">
        <a href="#TopLM" class="LMRRGTT">Go To Top</a>
        <a href="/" class="LMRRRTH">Return To Home</a>
        <p class="LMRREmail">hannahrichman.art@gmail.com</p>
    </div>
    <img src="/Images/Retro_Rainbow.gif" class="RRGif" alt=RRGif>
</div>
{/if}
{#if HPSelected}
<div class="HPSection">
    <img src="/Images/HP_BG.png" class="HPBG" alt=HPBG>
    <img src="/Images/HP_Logo.png" class="HPLogo" alt=HPLogo>
    <img src="/Images/HappyPants.png" class="HPFull" alt=HPFull>
    <p class="HPParagraph">This client already had a finished logo and<br>requested only animation, asking for<br>something mischievious but also whimsical. I<br>decided to play into the mischief in the<br>beginning and aim to finish it off in a<br>whimsical manner at the end.</p>
    <div class="HPFooter">
        <a href="#TopLM" class="LMHPGTT">Go To Top</a>
        <a href="/" class="LMHPRTH">Return To Home</a>
        <p class="LMHPEmail">hannahrichman.art@gmail.com</p>
    </div>
    <img src="/Images/HappyPants.gif" class="HPGif" alt=HPGif>
</div>
{/if}
{#if KSelected}
<div class="KSection">
    <img src="/Images/K_BG.png" class="KBG" alt=KBG>
    <img src="/Images/K_Logo_Ideation.png" class="KIdeation" alt=KIdeation>
    <img src="/Images/K_Logo_Ideation_01.png" class="KIdeation01" alt=KIdeation01>
    <img src="/Images/K_Logo_Ideation_02.png" class="KIdeation02" alt=KIdeation02>
    <img src="/Images/K_Logo_Ideation_03.png" class="KIdeation03" alt=KIdeation03>
    <img src="/Images/KK_Logo_Ideation_07.png" class="KIdeation05" alt=KIdeation05>
    <img src="/Images/KK_Logo_Ideation_08.png" class="KIdeation06" alt=KIdeation06>
    <img src="/Images/K_Logo_Ideation_09.png" class="KIdeation04" alt=KIdeation04>
    <p class="KFirstParagraph">This client came to me with a logo for their illustration<br>and game development portfolio. They asked for<br>something ilustrative with cyberpunk themes that<br>includes a six-eyed bat and chromatic aberration using<br>magenta and cyan.</p>
    <p class="KSecondParagraph">I experimented with ideas leaning into<br>both technical designs and illustrative<br>designs, focusing on thicher shapes<br>so that when applying the chromatic<br>aberration it would still appear<br>readable. #1 was the desired logo,<br>with requests to experiment with the<br>shape of the eyes.</p>
    <p class="KThirdParagraph">I showed some options containing different font<br>vartiations/spacing and eye designs. The client<br>asked to combine the font of #4 along with the icon<br>of #6, giving us our final result.</p>
    <p class="KFourthParagraph">To finish things off, I added the requested<br>chromatic aberration, playing around with<br>different spacing and other effects. It was<br>decided to go with #4 and add an ever so slight<br>deep purple gradient to the logo overall.</p>
    <div class="KFooter">
        <a href="#TopLM" class="LMKGTT">Go To Top</a>
        <a href="/" class="LMKRTH">Return To Home</a>
        <p class="LMKEmail">hannahrichman.art@gmail.com</p>
    </div>
    <img src="/Images/Kurokamori.gif" class="KGif" alt=KGif>
</div>
{/if}