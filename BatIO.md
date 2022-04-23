
# BatIO
<p align="justify"> 
Этот модуль предназначен для того чтобы предоставить пользователю процедуры управления BatOS. Рекомендуется писать пользовательский код так чтобы он взаимодействовал с аппаратными модулями через этот модуль.
Для решения поставленной задачи модуль предоставляет, для использования пользовательским кодом ряд процедур, с помощью которых производится ввод/вывод данных.  

Эти процедуры заполняют данными очереди вывода на SPI и TWI. В данном случае реализован вывод данных на микросхемы AD9833 и SSD1306.  

Все новые модули должны предоставлять пользовательский интерфейс, добавляя процедуры в этот модуль. Остальные части кода относятся к реализации, поэтому рекомендуется ограничивать к ним область видимости.  

На блоксхеме ниже показана процедура предоставляемая пользовательскому коду для реализации вывода на экран  

### 1.BPrintf(char Mod,char *MasOut , char Str, char Col)
![BPrintf](https://github.com/DimaBataron/AVRProject/blob/master/GitWiki/BatIO-Print.png)  

Как видно по блоксхеме код реализован с использованием вызова множества процедур, все эти процедуры очень просты и занимаются лишь тем что формируют очереди для процедур обработки очередей из
[BatOS](https://github.com/DimaBataron/AVRProject/wiki/BatOS)
Эта процедура ставит в очередь данные для вывода символов на экран SSD1306. Но это не обязательно вы всегда можете заменить вызываемые процедуры из _Processing()_ модуля _BatOS_ .  

Код процедур вызываемых из _Bprintf(char Mod,char *MasOut , char Str, char Col)_
```c
//Процедура постановки в очередь вывода строки
//Попробовать сохранить адрес передаваемый в процедуру в массиве данных.
//Очистится ли строка передаваемая в процедуру??
void QueuingStr(char *MasOut){
	//добавить процедуру монитора очереди( нужно ли отправлять старт стоп и т.д)
	//Нужна ли здесь эта процедура?
	QueueProc[PoinProc++] = TrMasByte; //Запись процедуры в очередь
	QueueProc[PoinProc] = 0xFF;        //Признак конца очереди
	//Запись адреса массива символов в массив данных
	DataQueue[PoinQue++] =(char)((int)MasOut >> 8); //Запись старших байт адреса
	DataQueue[PoinQue++] =(char)MasOut; // запись младших байт
}
//Процедура постановки в очередь вывода одного символа
void QueuingSym(char ChaQ){
	QueueProc[PoinProc++]=PrintChar; // Вывод символа
	QueueProc[PoinProc] = 0xFF;        //Признак конца очереди
	DataQueue[PoinQue++]=ChaQ ;      // Сохранение кода символа в массиве данных процедур
}

//Процедура постановки в очередь вывода позиционирования строки
void QueuingLine(char Nstr){
       QueueProc[PoinProc++]= SetLine; //Запись процедуры в очередь
	   QueueProc[PoinProc] = 0xFF;      
	   MasPosYk[CountMasWr++] = Nstr;    // начальная строка для записи
	   MasPosYk[CountMasWr++] = 7;       // Конечная строка может быть 7 вместо 0??
}

//Процедура постановки в очередь вывода позиционирования столбца
void QueuingColon(char Ncol){
	 QueueProc[PoinProc++]= SetColomn; // запись процедуры в очередь
	 QueueProc[PoinProc] = 0xFF;        //Признак конца очереди
	 MasPosYk[CountMasWr++] = Ncol;    // начальный столбец для записи
	 MasPosYk[CountMasWr++] = 15;      // Конечная строка может быть 7 вместо 0??
}
//Процедура постановки вывода байта из памяти программ очищает положение старого байта. Добавить вывод одного
//символа
void QueuingOutPM(char *ProgMemor, char Str, char Col){
	QueuingLine(OldStr); // Постановка в очередь очистки 
	QueuingColon(OldCol);
	QueuingCleanSSD(1); 
	QueuingLine(Str); // Постановка в очередь вывода
	QueuingColon(Col);
	OldStr = Str;
	OldCol = Col;
	QueueProc[PoinProc++]= OutPMem; // // Номер процедуры в очередь
	QueueProc[PoinProc]= 0xFF;		// признак конца очереди
	DataQueue[PoinQue++] =(char)((int)ProgMemor >> 8); //Запись старших байт адреса
	DataQueue[PoinQue++] =(char)ProgMemor; // запись младших байт
}
//Процедура постановки в очередь вывода числа
void QueuingPrintNum(char *MasOut){// MasOut это число unsignet int.
// т.е. от 0 до 65535 запишем туда 12345 (и получим цифры в отдельности)
//В порядке возрастания(от младшего разряда к старшему)
	 unsigned int Num = MasOut; // Запоминаем число
	 unsigned char i=0;
	 QueueProc[PoinProc++] = PrintNum;
	 QueueProc[PoinProc] = 0xFF;
	 for(i=0; i<5; i++){ // получаем символы числа
		  DataQueue[PoinQue++] = (char)(Num%10);
		  Num = Num/10;
	 }
}
```   

Кроме процедур вывода информации на экран, библиотека предоставляет функционал для отправки информации на AD9833 по SPI. Но это не обязательно т.к. пользователь может переконфигурировать систему на вывод своей информации на любое другое устройство поддерживающее SPI.  

Перед отправкой информации по SPI, необходимые очереди формируются с помощью двух процедур. Процедуры не представляют особой сложности с чем связано отсутствие блок схем на данный код.  


### 2.SendFreqAD9833(unsigned long int Dec)  
```c
// процедура постановки в очередь отправку частоты на AD9833
void SendFreqAD9833(unsigned long int Dec){
	//запись номера задачи в массив для последующего вызова
	unsigned long int *MasSPI = 0;
	unsigned long int FreqReg;
	FreqReg =(unsigned long) Dec*11; // Округлил т.к. с целыми быстрее вычисления 10.7374
	FreqReg = ((FreqReg & 0xFFFF0000)<<2) | (FreqReg & 0x0000FFFF);
	FreqReg = ((FreqReg & 0x00008000) << 2) | (FreqReg & 0xFFFF7FFF);
	FreqReg = ((FreqReg & 0x00004000) << 2) | (FreqReg & 0xFFFFBFFF);
	//Указываю что использую регистр FREQ0
	FreqReg |= 0x40004000;
	SPIQue[WriteQueSPI++] = SendFreqK; // Записываю номер задачи в массив
	MasSPI = (unsigned long int *)(&SPIQue[WriteQueSPI]);
	*MasSPI = FreqReg; // Записываю 4байта в массив SPIQue
	WriteQueSPI +=4;
	SPIQue[WriteQueSPI]=0xFF; // признак конца записи
}
```  

### 3.SendModAD9833(unsigned char Mod)  

```c
void SendModAD9833(unsigned char Mod){
	SPIQue[WriteQueSPI++]=SendModK; // Режим
	SPIQue[WriteQueSPI++]=Mod;	 // Данные режима
	SPIQue[WriteQueSPI]=0xFF; // Признак конца записи
}
```

Полный код данного модуля находится по ссылке.
[BatIO](https://github.com/DimaBataron/AVRProject/blob/master/BatOS/BatIO.c)

</p>