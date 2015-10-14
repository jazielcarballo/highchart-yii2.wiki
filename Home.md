### How to use
Pie

`<?php 
echo Highcharts::widget([
		'scripts' => [
				'highcharts-more',
				'modules/exporting',
				'themes/grid-light',
		],
		'options' => [
				'title' => ['text' => 'Visitantes por Nivel Académico'],
				'plotOptions' => [
						'pie' => [
								'cursor' => 'pointer',
						],
				],
				'series' => [
						[ // new opening bracket
								'type' => 'pie',
								'name' => 'Elements',
								'data' => [
										['Preescolar 45', 50],
										['Primaria', 25],
										['Secundaria', 10],
										['Bachillerato', 10],
										['Licenciatura', 5]
								],
						] // new closing bracket
				],
		],
]);
?>`