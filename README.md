# Grafico_HeatMap

import seaborn as sb
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np
#data = {
#    "Categoria": ["A", "B", "C", "D"],
#    "Valores": [10, 20, 50, 25]
#}

#esse codigo de baixo é para o grafico de heatmap
np.random.seed(42)
data = pd.DataFrame({
    "x": np.random.rand(50),
    "y": np.random.rand(50),
    "z": np.random.rand(50)
})

df = pd.DataFrame(data)

corr = df.corr()

plt.title("Gráfico Scatterplot - Seaborn", fontweight="bold")
sb.set_theme(style = "whitegrid", palette="viridis")
#sb.scatterplot(data, x="Categoria", y="Valores")
#sb.barplot(data, x="Categoria", y="Valores")
sb.heatmap(corr, annot= True, cmap="coolwarm")
plt.show()
