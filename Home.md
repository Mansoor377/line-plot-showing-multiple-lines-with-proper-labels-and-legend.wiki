/;;

import matplotlib.pyplot as plt

labels = 'China', 'Europe', 'America', 'Bangladesh'
sizes = [40, 30, 20, 20]
colors = ['yellowgreen', 'gold', 'lightskyblue', 'lightcoral']
explode = (0, 0.1, 0, 0)
plt.pie(sizes, explode=explode, labels=labels, colors=colors,
        autopct='%1.1f%%', shadow=True, startangle=90)
plt.axis('equal')
plt.title('Year 2023 GDP')
plt.show()


