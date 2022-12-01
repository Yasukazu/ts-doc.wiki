<button type="button" id="nav-on-off" onclick="nav_on_off()">Index on / off</button>
<nav id="nav-bar">
  <a href="#s-1">Section 1</a>
</nav>
<section id="s-1">
  <h2>Section 1</h2>
</section>
<script>
document.getElementById("nav-bar").style.display ="none";

function nav_on_off(){
	const nav_bar = document.getElementById("nav-bar");

	if(p1.style.display=="block"){
		p1.style.display ="none";
	} else {
		p1.style.display ="block";
	}
}
</script>


