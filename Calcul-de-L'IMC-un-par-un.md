<html>
    <head>
       <title>Calcul de l'IMC</title>
	</head>
	
    <body>
	    <P>Veuillez saisir la masse (en kg) et la taille (en m) de l'individu.</P>
		<P>Masse : <input type="number" id="inputMasse" value=90></P>
		<P>Taille : <input type="number" id="inputTaille" value=1.70></P>
		<button onclick="calculDeLimc()">Cliquer ici pour calculer l'IMC</button>
		<p id="resultats"></p>
		<p id="interpretation"></p>
    </body>
	
	<script>
        function calculDeLimc () {	
	        let masse=inputMasse.value;
			let taille=inputTaille.value;
			let imc=Math.round(masse/(taille*taille));
			resultats.innerHTML = "L'IMC calculé est égal à "+imc+" kg/m2";
			if (imc>30) {
			    interpretation.innerHTML= "D'après l'OMS l'individu souffre d'obésité.";
			} else if (imc>25){
			    interpretation.innerHTML= "D'après l'OMS l'individu souffre de surpoids.";
			} else {	
			     interpretation.innerHTML= "";
			}
	    }
	</script>
</html>