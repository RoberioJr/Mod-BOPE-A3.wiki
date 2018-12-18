RDR_fnc_AdcSubGrana
Uso:
	[BOOL,VAL,TIPO] Call RDR_fnc_AdcSubGrana;
	
	BOOL: True = Adicionar | False = Remover
	VAL: Valor A Ser Processado
	TIPO: Dinheiro = 0 | Banco = 1;

Ex: Adicionar R$100,00 Da Carteira Do Jogador
[True,100,0] Call RDR_fnc_AdcSubGrana; 

RDR_fnc_Notificar
Uso:
        ["MENSAGEM","TIPO"] remoteExec ["RDR_fnc_Notificar","ALVO"];
        MENSAGEM: Texto
        TIPO:
    1 - TitleText;
    2 - SystemChat;
    3 - Hint;
    4 - Hint ParseText;
ALVO: 
    West: Todos Os Jogadores BOPE
    East: Todos Os Jogadores CV
    Independent: Todos || PCC
    -2: Todos Os Jogadores

Ex: Mensagem Do Tipo TitleText Para Todos Os Jogadores
["Iae Men kk",1] remoteExec ["RDR_fnc_Notificar",-2];