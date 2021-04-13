Welcome to the github-slideshow wiki!
!DOCTYPE html>
<html class="{% if site.solarized.theme %}{{site.solarized.theme}}{% else %}dark{% endif %}">
<head>
  {% include head.html %}
</head>
<body>
	<div class="reveal">
		<div class="slides">
			{{ content }}
		</div>
	</div>
	{% include script.html %}
</body>
</html>
© 2021 GitHub, Inc.
