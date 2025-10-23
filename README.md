# static-web-page
using Html Css colors normal Page
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="./iconstask.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/7.0.1/css/all.min.css">
</head>

<body>
    <div id="main">

        <div class="mainbro">
            <br><br><br>


            <div class="main1">

                <div class="maininner1">
                    <div class="innerbox1">
                        <h3>Property Tax Status/Paytax</h3>
                    </div>
                    <div class="innerbox2">
                        <i class="fa-solid fa-shield-halved"></i>
                    </div>
                </div>
                <div class="maininner2">
                    <div class="innerbox1">
                        <h3>Property Tax/CellPhone Tower-Calculate</h3>
                    </div>
                    <div class="innerbox2">
                        <i class="fa-solid fa-calculator"></i>
                    </div>
                </div>
                <div class="maininner3">
                    <div class="innerbox1">
                        <h3>Property Tax Rules/Procedure</h3>
                    </div>
                    <div class="innerbox2">
                        <i class="fa-solid fa-book"></i>
                    </div>
                </div>
            </div>



            <div class="main1">
                <div class="maininner1">
                    <div class="innerbox1">
                        <h3>Property tax online payment Receipt</h3>
                    </div>
                    <div class="innerbox2">
                        <i class="fa-solid fa-computer"></i>
                    </div>
                </div>
                <div class="maininner2">
                    <div class="innerbox1">
                        <h3>Street Rates</h3>
                    </div>
                    <div class="innerbox2">
                        <i class="fa-solid fa-road"></i>
                    </div>
                </div>
                <div class="maininner3">
                    <div class="innerbox1">
                        <h3>New bill number search</h3>
                    </div>
                    <div class="innerbox2">
                        <i class="fa-solid fa-magnifying-glass"></i>
                    </div>
                </div>
            </div>



            <div class="main1">
                <div class="maininner1">
                    <div class="innerbox1">
                        <h3>Know your Zone&Division</h3>
                    </div>
                    <div class="innerbox2">
                        <i class="fa-solid fa-location-crosshairs"></i>
                    </div>
                </div>
                <div class="maininner2">
                    <div class="innerbox1">
                        <h3>Know your application Status</h3>
                    </div>
                    <div class="innerbox2">
                        <i class="fa-solid fa-shield"></i>
                    </div>
                </div>
                <div class="maininner3">
                    <div class="innerbox1">
                        <h3>Contact Us</h3>
                    </div>
                    <div class="innerbox2">
                        <i class="fa-solid fa-address-card"></i>
                    </div>
                </div>
            </div>



            <div class="main1">
                <div class="maininner1">
                    <div class="innerbox1">
                        <h3>Mobile number and emailid registration</h3>
                    </div>
                    <div class="innerbox2">
                        <i class="fa-solid fa-address-card"></i>
                    </div>
                </div>
                <div class="maininner2">
                    <div class="innerbox1">
                        <h3>New Assessment</h3>
                    </div>
                    <div class="innerbox2">
                        <i class="fa-solid fa-address-card"></i>
                    </div>
                </div>
                <div class="maininner3">
                    <div class="innerbox1">
                        <h3>Name-Transfer</h3>
                    </div>
                    <div class="innerbox2">
                        <i class="fa-solid fa-address-card"></i>
                    </div>
                </div>
            </div>



            <div class="main1">
                <div class="maininner1">
                    <div class="innerbox1">
                        <h3>Sub-Division</h3>
                    </div>
                    <div class="innerbox2">
                        <i class="fa-solid fa-address-card"></i>
                    </div>
                </div>
                <div class="maininner2">
                    <div class="innerbox1">
                        <h3>amalgamation</h3>
                    </div>
                    <div class="innerbox2">
                        <i class="fa-solid fa-address-card"></i>
                    </div>
                </div>
                <div class="maininner3">
                    <div class="innerbox1">
                        <h3>Objection</h3>
                    </div>
                    <div class="innerbox2">
                        <i class="fa-solid fa-address-card"></i>
                    </div>
                </div>
            </div>

        </div>

    </div>

</body>

</html>




css




body{
    background-color: rgba(232, 224, 224, 0.817);
}

#main{
    border: 2px solid white;
    background-image: radial-gradient(pink, white);
    
    height: 570px;
    display: flex;
    align-items: center;
    justify-content: center;

}

.mainbro{
    /* border: 1px solid black; */
    background-image: radial-gradient(pink, white);
    height: 90%;
    box-shadow: 1px 1px 6px rgb(190, 177, 177);
    width: 85%;
    /* align-items: center; */
}

.main1{
    height: 15%;
    width: 100%;
    border: 2px solid blue;
    border: none;
    display: flex;
    justify-content: space-evenly;
    align-items: center;

}




.maininner1,.maininner2,.maininner3{
/* border: 1px solid blue; */
height: 80%;
border-radius: 8px;
display: flex;
align-items: center;
justify-content: space-evenly;
box-shadow: 1px 1px 5px  rgb(143, 134, 134) ;
}

.maininner1{
    width: 30%;
}

.maininner2{
    width: 30%;
}

.maininner3{
    width: 30%;
}
.maininner1:hover{
    border: 1px solid black;
    cursor: pointer;
    box-shadow: 1px 5px 10px rgb(93, 93, 197);
}

.maininner2:hover{
    border: 1px solid black;
    cursor: pointer;
    box-shadow: 1px 5px 10px rgb(93, 93, 197);
}

.maininner3:hover{
    border: 1px solid black;
    cursor: pointer;
    box-shadow: 1px 5px 10px rgb(93, 93, 197);
}

.innerbox1,.innerbox2{
    /* border: 2px solid red; */
    border: none;
    height:90%;
    
}
.innerbox1{
    width:80% ;
}

.innerbox2{
    width:10%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 30px;

}




output 

