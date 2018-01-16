# Звуковое оформление для скриптов

Функция отвечает за озвучку действий скриптов. На входе воспринимает три массива — частота звука (Frequency), длительность звука (Length) и длительность задержки между звуками (Delay). Данные указываются в герцах и миллисекундах.


# Применение:
# $beMel Frequency=({"1568.0"; "1318.5"; "1046.5"}) Length=({"100"}) Delay=({"100"})
# $beMel Frequency=({"1568.0"; "1318.5"; "1046.5"}) Length=({"100"; "200"; "300"}) Delay=({"100"; "200"; "300"})

`:global beMel do={`
	`set $Nm [len $Frequency];`
	`do {`
		`if (([len $Length])>1) do={set $Ln [($Length->$Nm)];} else={set $Ln [($Length->0)];}`
		`if (([len $Delay])>1) do={set $Dn [($Delay->$Nm)];} else={set $Dn [($Delay->0)];}`
		`execute "beep frequency=$[($Frequency->$Nm)] length=$($Ln)ms ";`
		`delay "$($Dn+10) ms";`
		`set $Nm ($Nm-1);`
		`set $Ln ($Ln-1);`
	`} while ($Nm>-1);`
	`delay 500ms;`
`}`
