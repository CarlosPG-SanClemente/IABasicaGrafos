# Descrición

Emprega este arquivo para describir os cambios do teu proxecto.

Utiliza o formato en markdown coas marcas básicas que aparcen no seguinte exemplo:

# Título principal
## Subtítulo

Cambios realizados.
- Borrei todos os WP e volvinos crear novos de 0.
- Engadin unha nova zona cunha bomba nuclear sen estoupar co seu WP. Mantiven o resto de zonas.
- Modifiquei os WP do array cos novos e tamén os links.
- Canvas: Novo método para a acción do novo botón Go To Nuke
```csharp
    public void GotoNuke() {
        graph.AStar(currentNode, waypoints[0]);
        currentWP = 0;
    }
```

[Ligazón]https://github.com/CarlosPG-SanClemente/IABasicaGrafos


