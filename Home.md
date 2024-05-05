### Mynband af spilun leiks (e. walkthrough)
[Myndband](https://youtu.be/albhR4Yy8kg)


### Stutt lýsing á leik og viðbótum frá þér:

Leikurinn byrjar og þú getur ýtt á x til að tala við karakter(npc) sem segir þér að laga vélmennin, þú getur skota vélmenni með því að nota c takkann


### Upphafs scena/UI og lokasena/UI:
Ég bjó til 2 scenur sem heita menu og end og setti þau i build settings:

![image](https://github.com/Kun41/fictional-giggle-4/assets/101693472/0a4e3222-694b-42b1-8599-8da0daa0aaef)

í menu eg er með: Canvas>image og canvas>button

![image](https://github.com/Kun41/fictional-giggle-4/assets/101693472/c14888e5-6eab-487a-8d96-06bb771440c8)

eg er með sama skrift fyrir end og menu, bæði loadar scenu með index 1 sem er main leikur.


![image](https://github.com/Kun41/fictional-giggle-4/assets/101693472/55cc34f7-414d-42be-967b-7415fcc5f707)

og svo til að skifta yfir i end scenið eg notaði þessa if block:
`        if (currentHealth <= 0)
        {
            SceneManager.LoadScene("End"); 
        }`
i rubycontroller
## Leikin er í build og öll skriftur eru í: [game](https://github.com/Kun41/fictional-giggle-4/tree/main/game/scripts)