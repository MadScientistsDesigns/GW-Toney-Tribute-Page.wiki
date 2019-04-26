<!-- freeCodeCamp Tribute Page Project for Responsive Web Design
Elizabeth Hildreth
4/25/2019  -->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, 
                   initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <link rel="stylesheet" href="style.css">
    <title>Gerald Wages Toney</title>
</head>

<!-- BODY -->

<body translate= "no" class="bodyBorder">
    <!-- User Story #1 element with a corresponding id="main", 
    which contains all other elements-->
    <main id="main">
        <!-- User Story #2 element with a corresponding id="title", 
        which contains a string (i.e. text) that 
        describes the subject of the tribute page-->
        <h1 id="title">Gerald Wages Toney</h1>
        <div id="subtitle"><i><p>Father, Grandfather, WWI Veteran, and Gulf Oil Production Foreman</p></i></div>

        <!-- User Story #3 div element with a 
        corresponding id="img-div"-->
        <div id="img-div">
            <!-- User Story #4 Within the img-div element, 
            I should see an img element with a 
            corresponding id="image"-->
            <a><img src="image.jpg" id="image" alt="GW Toney in oil field with men" class="center"></img></a>

            <!-- User Story #5 Within the img-div element, 
            I should see an element with a corresponding 
            id="img-caption" that contains textual content 
            describing the image shown in img-div-->
            <p id="img-caption">Gerald Toney, second from left, in the East Texas Oil Field</p>
        </div>

        <div id="tribute-info" 
            style="position: relative !important; z-index: 99999 !important">
            <!-- User Story #6: I should see an element with a 
            corresponding id="tribute-info", which contains 
            textual content describing the subject of the 
            tribute page. -->
            <h2> A timeline of Gerald Toney's life:</h2>
            <ul>
                <li><strong>1898</strong> • born on August 17, 1898, in Texas
                    to Medora Elizabeth Shamburger, age 38, and
                    Benjamin Hamilton Toney, age 46.
                    17 Aug 1898 • Texas, USA</li>
                <li><strong>1900</strong> • Justice Precinct 5, Wood, Texas, USA</li>
                <li><strong>1905</strong> • mother Medora Elizabeth passed away on
                    August 4, 1905, in Hawkins, Texas, at the age of 45.</li>
                <li><strong>1917</strong> • entered in the military on
                    February 12, 1917, when he was 18 years old.</li>
                <li><strong>1920</strong> • stationed at Fort McIntosh, Webb, Texas, USA</li>
                <li><strong>1920</strong> • honorably discharged from military service </li>
                <li><strong>1921</strong> • began work at Gulf Oil </li>
                <li><strong>1923</strong> • married Bula "Beulah" Fay Houston in Navarro, 
                    Texas, on August 8, 1923, when he was 24 years old.</li>
                <li><strong>1938</strong> • father Benjamin Hamilton passed away on May 31, 1938,
                    in Hawkins, Texas, at the age of 85.</li>
                <li><strong>1940</strong> • son Gerald Wages Jr was born on November 12, 1940, in 
                    Kilgore, Texas. He was 42.</li>
                <li><strong>1942</strong> • registered for the World War II draft at the age of 44.</li>
                <li><strong>1950s</strong> • worked as a field supervisor for Gulf Oil over a vast 
                    portion of the East Texas field</li>
                <li><strong>1956</strong> • retired from Gulf Oil after a policy change required all 
                    bosses to have a college education</li>
                <li><strong>1956</strong> • went to work for Rans Jenkins who owned Jenkins 
                    Pump & Electric and overhauled pumps until he retired</li>
                <li><strong>1982</strong> • died on February 21, 1982, in Kilgore, Texas, he was 
                    83 years old.</li>
            </ul>
        </div>
            <blockquote>
                <p><i>The measure of who we are is what we do with what we have.</i></p>
                <div><i>-- Vince Lombardi</i></div>
            </blockquote>
            <!-- User Story #7: I should see an a element with 
        a corresponding id="tribute-link", which links to 
        an outside site that contains additional information 
        about the subject of the tribute page. HINT: You must 
        give your element an attribute of target and set it 
        to _blank in order for your link to open in a new tab 
        (i.e. target="_blank") -->
            <h3>Learn more about Gerald on 
            <a href="https://www.ancestry.com/family-tree/person/tree/86531584/person/38533791010/story"
                target="_blank" id="tribute-link">Ancestry.com</a>
            </h3>
    </main>
<style>
/* freeCodeCamp Tribute Page Project for Responsive Web Design
Elizabeth Hildreth
4/25/2019  */


body {
    width: 95%;
    position: relative;
    color: darkslategray;
}
.bodyBorder {
    border-color: white;
    border-width: 10px;
    border-style: solid;   
}
#main {
    background: rgb(238, 237, 237);
    border-color: white;
    border-width: 1px;
    border-style: solid; 
    border-radius: 2%;
}

/* User Story #8: The img element should responsively 
resize, relative to the width of its parent element,  
without exceeding its original size. NOTE: CSS */
/* User Story #9: The img element should be centered 
within its parent element. NOTE: CSS */
img {
    max-width: 95%;
    justify-self: center;
}

.center {
    display: block;
    margin-left: auto;
    margin-right: auto;
    width: 95%;
    padding-top: 5px;
}
#img-caption {
    text-align: center;
    font-size: 18px;
    padding-bottom: 5px;
}
#img-div {
    background: white;
    margin: 7px 7px 2px 7px;
}
#title {
    text-align: center;
}
#subtitle {
    text-align: center;
    font-size: 18px;
}
h2 {
    text-align: center;
}
#tribute-info {
    margin: 0% 25% 0% 25%;
}
li {
    font-size: 19px;
}
blockquote {
    text-align: center;
    font-size: 1.5em;
}
h3 {
    text-align: center;
    font-size: 1.4em;
}

@media (max-width: 355px){
    body {
        width: 87%;
    }
    #subtitle {
        font-size: 15px;
    }
    #image-caption {
        font-size: 15px;
    }
    #tribute-info {
        margin: 0% 15% 10% 15%;
    }
    li {
        font-size: 15px;
    }
    h2 {
        text-align: center;
    }
}
</style
    <script src="https://cdn.freecodecamp.org/testable-projects-fcc/v1/bundle.js"></script>
</body>

</html>
