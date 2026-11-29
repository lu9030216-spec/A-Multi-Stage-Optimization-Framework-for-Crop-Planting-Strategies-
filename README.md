# A-Multi-Stage-Optimization-Framework-for-Crop-Planting-Strategies-
KOA实现、SQP求解器、蒙特卡洛模拟、消融实验
论文代码汇总
  说明：以下内容整理自论文附录中的代码，已修复 PDF 复制导致的空格丢失问题，并去除了页码标记（22–30）。代码逻辑保持与原稿一致。
目录
1. 数据可视化（附件1 / 附件2）
2. 遗传算法（Genetic Algorithm）
3. 数据随机增强与可视化
4. EEGNet 网络定义（PyTorch）
5. 序列二次规划（SQP）
6. 开普勒优化算法（Kepler Optimization Algorithm）
1. 数据可视化（附件1 / 附件2）
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

plt.rcParams['font.sans-serif'] = ['SimHei']  # 用来正常显示中文标签
plt.rcParams['axes.unicode_minus'] = False    # 用来正常显示负号

# 读取Excel中的数据
df_plot_info = pd.read_excel('附件1.xlsx', sheet_name='乡村的现有耕地')        # 地块信息
df_crop_info = pd.read_excel('附件1.xlsx', sheet_name='乡村种植的农作物')      # 作物信息
df_planting_2023 = pd.read_excel('附件2.xlsx', sheet_name='2023年的农作物种植情况')  # 2023年种植情况
df_planting_stats = pd.read_excel('附件2.xlsx', sheet_name='2023年统计的相关数据')    # 产量、成本、销售价格

# 作物分布可视化
plt.figure(figsize=(10, 6))
sns.countplot(data=df_crop_info, x='作物类型', palette='Set2')
plt.title('作物类型分布')
plt.show()

# 各类地块的面积分布
plt.figure(figsize=(10, 6))
sns.barplot(data=df_plot_info, x='地块类型', y='地块面积/亩', estimator=sum, palette='Set3')
plt.title('各类地块的面积分布')
plt.show()

# 农作物的亩产量与成本的散点图
plt.figure(figsize=(10, 6))
sns.scatterplot(data=df_planting_stats, x='亩产量/斤', y='种植成本/(元/亩)',
                hue='作物名称', palette='Set1')
# 图例分为两列
plt.legend(loc='upper left', bbox_to_anchor=(1, 1), ncol=2)  # ncol=2 将图例分成2列
plt.title('农作物亩产量与种植成本的关系')
plt.tight_layout()
plt.show()

# 检查'亩产量/斤'和'销售单价/(元/斤)'的数据类型
# print(df_planting_stats[['亩产量/斤', '销售单价/(元/斤)']].dtypes)
#
# # 将这些列转换为数值类型，并处理任何错误的值或缺失值
# df_planting_stats['亩产量/斤'] = pd.to_numeric(df_planting_stats['亩产量/斤'], errors='coerce')
# df_planting_stats['销售单价/(元/斤)'] = pd.to_numeric(df_planting_stats['销售单价/(元/斤)'], errors='coerce')
# 检查是否存在任何缺失值

# 作物种植成本与收益对比（带误差条）
plt.figure(figsize=(12, 8))
sns.barplot(data=df_planting_stats, x='作物名称', y='种植成本/(元/亩)',
            palette='Blues', ci='sd', label='种植成本')
# sns.barplot(data=df_planting_stats, x='作物名称', y='总收益/(元/亩)',
#             palette='Greens', ci='sd', label='总收益')
plt.legend()
plt.xticks(rotation=45, ha='right')
plt.title('作物种植成本与收益对比（带误差条）')
plt.tight_layout()
plt.show()

# 地块种植作物的分布饼图
plt.figure(figsize=(8, 8))
df_plot_crop_distribution = df_planting_2023.groupby('作物名称')['地块面积/亩'].sum()
# 绘制饼图
df_plot_crop_distribution.plot.pie(autopct='%1.1f%%', startangle=140,
                                   cmap='Set3', figsize=(8, 8))
plt.title('2023年各地块种植作物的分布情况')
plt.ylabel('')  # 去掉y轴标签
plt.show()
2. 遗传算法（Genetic Algorithm）
import numpy as np
import matplotlib.pyplot as plt

# 目标函数：我们现在希望最大化的目标函数
def objective_function(x):
    return np.sum(x**8 - x**3 + x**2 + 28 + x)


# 初始化种群
def initialize_population(pop_size, dimensions, lower_bound, upper_bound):
    return np.random.uniform(low=lower_bound, high=upper_bound, size=(pop_size, dimensions))


# 选择操作：锦标赛选择
def tournament_selection(population, fitness, tournament_size=3):
    selected = np.random.randint(len(population), size=tournament_size)
    selected_fitness = fitness[selected]
    winner_idx = np.argmax(selected_fitness)  # 选择最大适应度
    return population[selected[winner_idx]]


# 交叉操作
def crossover(parent1, parent2, crossover_rate=0.8):
    if np.random.rand() < crossover_rate:
        point = np.random.randint(1, len(parent1))
        child1 = np.concatenate((parent1[:point], parent2[point:]))
        child2 = np.concatenate((parent2[:point], parent1[point:]))
    else:
        child1, child2 = parent1, parent2
    return child1, child2


# 变异操作
def mutation(individual, mutation_rate=0.02, lower_bound=-5, upper_bound=5):
    if np.random.rand() < mutation_rate:
        index = np.random.randint(len(individual))
        individual[index] = np.random.uniform(lower_bound, upper_bound)
    return individual


# 遗传算法
def genetic_algorithm(pop_size, dimensions, lower_bound, upper_bound,
                      generations, crossover_rate, mutation_rate):
    # 初始化种群
    population = initialize_population(pop_size, dimensions, lower_bound, upper_bound)
    best_fitness_history = []
    for gen in range(generations):
        # 计算适应度
        fitness = np.array([objective_function(ind) for ind in population])
        best_fitness_history.append(np.max(fitness))  # 记录每一代的最大适应度

        # 新的种群
        new_population = []
        while len(new_population) < pop_size:
            # 选择父母
            parent1 = tournament_selection(population, fitness)
            parent2 = tournament_selection(population, fitness)
            # 交叉生成后代
            child1, child2 = crossover(parent1, parent2, crossover_rate)
            # 变异操作
            child1 = mutation(child1, mutation_rate, lower_bound, upper_bound)
            child2 = mutation(child2, mutation_rate, lower_bound, upper_bound)
            # 添加到新种群中
            new_population.append(child1)
            new_population.append(child2)

        # 更新种群
        population = np.array(new_population[:pop_size])
    return best_fitness_history


# 设置遗传算法参数
pop_size = 50
dimensions = 5
lower_bound = -5
upper_bound = 5
generations = 100
crossover_rate = 0.8
mutation_rate = 0.02

# 运行遗传算法
fitness_history = genetic_algorithm(pop_size, dimensions, lower_bound, upper_bound,
                                    generations, crossover_rate, mutation_rate)

# 绘制适应度变化趋势图
plt.plot(fitness_history)
plt.title('Fitness Evolution Over SQP')
plt.xlabel('Generation')
plt.ylabel('Best Fitness')
plt.grid(True)
plt.show()
3. 数据随机增强与可视化
import numpy as np
import matplotlib.pyplot as plt

# 生成原始数据
np.random.seed(888)  # 为了结果可复现
x = np.arange(0, 100)
data = np.sin(x * 0.2 + x**2 - x + x**5 + x**7) + 100 + np.random.normal(0, 0.1, size=x.shape)  # 模拟的随机数据

# 生成正负5%的扰动范围
perturbation_rate = np.random.uniform(-0.01, 0.05, size=data.shape)
upper_bound = data * (1 + 0.05)              # 增强部分的上界 +5%
lower_bound = data * (1 - 0.01)              # 增强部分的下界 -1%
enhanced_data = data * (1 + perturbation_rate)  # 随机增强后的实际数据

# 绘制原始数据曲线
plt.plot(x, data, label='Original Data', color='blue')
# 绘制增强后的曲线
plt.plot(x, enhanced_data, label='Enhanced Data', color='red')
# 绘制上下界
plt.fill_between(x, lower_bound, upper_bound, color='orange', alpha=0.3, label='Enhancement Range')
# 绘制上下界的线条
plt.plot(x, upper_bound, '--', color='green', label='Upper Bound (+5%)')
plt.plot(x, lower_bound, '--', color='purple', label='Lower Bound (-1%)')
# 添加图例和标题
plt.legend()
plt.title('Data with Random Enhancement (-1%~5%)')
plt.xlabel('X-axis')
plt.ylabel('Y-axis')
plt.grid(True)
plt.show()
4. EEGNet 网络定义（PyTorch）
from __future__ import absolute_import

import torch
import torch.nn as nn
import torch.nn.functional as F


class EEGNet(nn.Module):
    """2D convolutional neural network for single EEG frame."""

    VALID_ENDPOINT = ('logit', 'predict')

    def __init__(self, num_class, input_channel, hidden_size, kernel_size, stride,
                 avgpool_size=4, dropout=0.1):
        super(EEGNet, self).__init__()
        assert len(kernel_size) == len(hidden_size)
        assert len(kernel_size) == len(stride)
        self.num_layer = len(kernel_size)
        self.num_class = num_class
        self.input_channel = input_channel
        self.dropout = dropout

        in_channel = self.input_channel
        layer = 1
        self.projections = nn.ModuleList()
        self.residualnorms = nn.ModuleList()
        self.convolutions = nn.ModuleList()
        self.batchnorms = nn.ModuleList()
        for out_channel, kernel_width, s in zip(hidden_size, kernel_size, stride):
            pad = (kernel_size - 1) // 2
            self.projections.append(
                nn.Conv1d(in_channel, out_channel, kernel_size=1, stride=s, bias=False)
                if in_channel != out_channel or s != 1 else None
            )
            self.residualnorms.append(
                nn.BatchNorm2d(out_channel)
                if in_channel != out_channel or s != 1 else None
            )
            self.convolutions.append(
                nn.Conv2d(in_channel, out_channel, kernel_size=kernel_width,
                          stride=s, padding=pad, bias=False)
            )
            self.batchnorms.append(nn.BatchNorm2d(out_channel, eps=1e-5, affine=True))
            in_channel = out_channel

        # avgpool_size should equal to size of the featuremap,
        # otherwise self.predict will break.
        self.avgpool = nn.AvgPool2d(kernel_size=avgpool_size)
        self.predict = nn.Linear(hidden_size[-1], self.num_class, bias=True)

    def forward(self, x, endpoint='predict'):
        if endpoint not in self.VALID_ENDPOINT:
            raise ValueError('Unknown endpoint {:s}'.format(endpoint))
        for proj, rbn, conv, bn in zip(self.projections, self.residualnorms,
                                       self.convolutions, self.batchnorms):
            if proj is not None:
                residual = proj(x)
                residual = rbn(residual)
            else:
                residual = x
            x = F.dropout(x, p=self.dropout, training=self.training)
            x = conv(x)
            x = bn(x)
            x = (x + residual)
            x = F.relu(x)
            x = self.avgpool(x)
        if endpoint == 'logit':
            return x
        x = self.predict(x)
        return x
5. 序列二次规划（SQP）
import numpy as np
from scipy.optimize import minimize


class SQP:
    def __init__(self, objective_func, grad_objective_func, constraints, grad_constraints,
                 tol=1e-6, max_iter=100):
        """
        SQP算法的初始化
        参数:
        objective_func: 目标函数，形式为 f(x)
        grad_objective_func: 目标函数的梯度，形式为 ∇f(x)
        constraints: 约束函数列表，每个约束为 g(x) ≤ 0 或 h(x) = 0
        grad_constraints: 约束的梯度列表，每个约束的梯度形式为 ∇g(x) 或 ∇h(x)
        tol: 收敛容差
        max_iter: 最大迭代次数
        """
        self.objective_func = objective_func
        self.grad_objective_func = grad_objective_func
        self.constraints = constraints
        self.grad_constraints = grad_constraints
        self.tol = tol
        self.max_iter = max_iter

    def solve(self, x0):
        """
        解决优化问题
        参数:
        x0: 初始解
        返回:
        最优解和最优目标函数值
        """
        x = np.array(x0)
        n = len(x)
        for iteration in range(self.max_iter):
            # 计算目标函数的梯度和约束的梯度
            grad_f = self.grad_objective_func(x)
            A = np.array([grad(x) for grad in self.grad_constraints])
            b = -np.array([con(x) for con in self.constraints])

            # 设置二次规划问题的目标函数 (1/2* dx^T * H * dx + ∇f^T * dx)
            def qp_objective(dx):
                return 0.5 * np.dot(dx.T, dx) + np.dot(grad_f, dx)

            # 设置等式约束 (A * dx = -g(x))
            eq_constraints = [
                {'type': 'eq', 'fun': lambda dx, A=A, b=b: np.dot(A, dx) + b}
            ]

            # 求解二次规划子问题
            res = minimize(qp_objective, np.zeros(n), constraints=eq_constraints, method='SLSQP')
            if not res.success:
                raise ValueError("QP solver failed")

            # 更新 x: x = x + dx
            dx = res.x
            x = x + dx

            # 检查收敛
            if np.linalg.norm(dx) < self.tol:
                print(f"Converged in {iteration + 1} iterations")
                return x, self.objective_func(x)

        print("Reached maximum iterations without convergence")
        return x, self.objective_func(x)


# 使用示例
def obj_func(x):
    return x[0]**2 + x[1]**2


def grad_obj_func(x):
    return np.array([2 * x[0], 2 * x[1]])


def constraint1(x):
    return x[0] + x[1] - 1  # x0 + x1 = 1


def grad_constraint1(x):
    return np.array([1, 1])


# 初始化SQP类
sqp_solver = SQP(objective_func=obj_func,
                 grad_objective_func=grad_obj_func,
                 constraints=[constraint1],
                 grad_constraints=[grad_constraint1])

# 初始解
x0 = [0.5, 0.5]

# 求解
solution, obj_value = sqp_solver.solve(x0)
print(f"Optimal solution: {solution}")
print(f"Objective value at optimal solution: {obj_value}")
6. 开普勒优化算法（Kepler Optimization Algorithm）
import numpy as np


class KeplerOptimizationAlgorithm:
    def __init__(self, objective_func, n_planets=30, max_iter=100, alpha=0.99, beta=0.05,
                 lower_bound=-10, upper_bound=10, dim=2):
        """
        开普勒优化算法的初始化
        参数:
        objective_func: 目标函数，形式为 f(x)
        n_planets: 行星数量
        max_iter: 最大迭代次数
        alpha: 行星收缩因子，控制行星轨道的逐步收缩
        beta: 行星波动因子，模拟行星围绕轨道的波动
        lower_bound: 解空间的下界
        upper_bound: 解空间的上界
        dim: 问题的维度
        """
        self.objective_func = objective_func
        self.n_planets = n_planets
        self.max_iter = max_iter
        self.alpha = alpha
        self.beta = beta
        self.lower_bound = lower_bound
        self.upper_bound = upper_bound
        self.dim = dim

    def initialize_planets(self):
        """
        初始化行星位置
        """
        return np.random.uniform(self.lower_bound, self.upper_bound,
                                 (self.n_planets, self.dim))

    def optimize(self):
        """
        开始优化过程
        """
        planets = self.initialize_planets()
        best_solution = None
        best_fitness = float('inf')
        for iteration in range(self.max_iter):
            # 计算每个行星的适应度值
            fitness = np.array([self.objective_func(planet) for planet in planets])

            # 找到最优行星（即具有最小目标函数值的行星）
            best_index = np.argmin(fitness)
            current_best_fitness = fitness[best_index]
            current_best_planet = planets[best_index]

            # 更新全局最优解
            if current_best_fitness < best_fitness:
                best_fitness = current_best_fitness
                best_solution = current_best_planet

            # 输出迭代信息
            print(f"Iteration {iteration + 1}, Best Fitness: {best_fitness}")

            # 更新行星的位置
            for i in range(self.n_planets):
                # 计算距离行星与最优行星的向量
                distance_vector = current_best_planet - planets[i]
                # 收缩轨道
                planets[i] = planets[i] + self.alpha * distance_vector
                # 添加行星波动（在轨道上波动）
                fluctuation = self.beta * np.random.uniform(-1, 1, self.dim)
                planets[i] = planets[i] + fluctuation
                # 确保行星位置在界限内
                planets[i] = np.clip(planets[i], self.lower_bound, self.upper_bound)

        return best_solution, best_fitness


# 使用示例
def sphere_function(x):
    return np.sum(x**2)


# 初始化开普勒优化算法
koa = KeplerOptimizationAlgorithm(objective_func=sphere_function,
                                  n_planets=50, max_iter=200,
                                  alpha=0.95, beta=0.1,
                                  lower_bound=-5, upper_bound=5, dim=3)

# 执行优化
best_solution, best_fitness = koa.optimize()
print(f"Optimal Solution: {best_solution}")
print(f"Best Objective Value: {best_fitness}")
