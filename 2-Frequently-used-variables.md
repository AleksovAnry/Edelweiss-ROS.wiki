# Часто используемые переменные


Поле "от кого" для E-mail.
#
	:global mlFrm [/tool e-mail get from];

Имя системы.
#
	:global syNme [/system identity get name];

Текущие дата и время.
#
	:global cuDte do={return ([/system clock get date]." ".[/system clock get time]);}