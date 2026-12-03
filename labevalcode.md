
import pandas as pd
import numpy as np

rows = [
    [1, 35, "up"],
    [2, 42, "up"],
    [3, 85, "down"],
    [4, 90, "down"],
    [5, 45, "up"],
    [6, 50, "up"],
    [7, 55, "up"],
    [8, 88, "down"]
]

df = pd.DataFrame(rows, columns=["interval", "CpuUsage", "status"])

print(df)

mean = df["CpuUsage"].mean()
std = df["CpuUsage"].std()

print("Mean =", mean)
print("Standard Deviation =", std)

arr = np.array(df["CpuUsage"])
count = 0

for i in arr:
    if i > mean:
        print(i)
        count += 1

print("Count =", count)

Max = df["CpuUsage"].idxmax()
print(df.loc[Max])
