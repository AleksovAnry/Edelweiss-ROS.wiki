Для того чтобы воспользоваться функциями библиотеки не только из консоли но и в других скриптах, необходимо добавить в эти скрипты глобальные переменные библиотеки. Как только переменные добавлены, функции становятся доступными для скрипта локально.

Добавляем в том случае, если библиотека не стартует вместе с системой.
#
	/system script run "Edelweiss";

Перечисляем нужные функции. Не стоит включать в каждый скрипт все функции сразу, добавляем только те, которые будут реально использоваться.
#
	:global mlFrm;
	:global syNme;
	:global cuDte;
	:global beMel;
	:global deArp;
	:global deCon;
	:global foDte;
	:global ifSta;
	:global ifDis;
	:global ifRun;
	:global flDel;
	:global mkDir;
	:global flCre;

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