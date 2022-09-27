Para criar um repositório com suas alterações você inicialmente deve criar seu repositório no github pelo próprio site

Após isso acessar a pasta das suas alterações
Clicar com o botão direito e dar o comando Git Bash Here
![image](https://user-images.githubusercontent.com/61522583/192650623-1eaeaf68-35e0-4abc-bb7b-a42c0a6a6e55.png)

Após isso realizar os mesmos comandos que aparecem na tela inicial de um novo repositório, esses daqui: 
```
echo "# aaaa" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/Lucas-Sandro-Rotermel-Franco/aaaa.git
git push -u origin main
```