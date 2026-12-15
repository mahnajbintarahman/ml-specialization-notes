# Gradient Descent

## Goal
Find the parameters **w** and **b** that make the cost function **J(w, b)** as small as possible.

It also works with many parameters, J(w₁, …, wₙ, b), and is used to train neural networks.

## How it works
1. Start with a guess (often w = 0, b = 0 for linear regression).
2. Find the direction of **steepest descent**.
3. Take a small step that way (change w and b a little).
4. Repeat until J settles at or near a minimum.

## Intuition
You are standing on a hill. Look all around, take a baby step in the steepest downhill direction, and repeat until you reach a valley.

## Local minima
A complex cost surface can have several valleys. Different starting points can end in different **local minima**.

Linear regression with squared error cost is bowl shaped, so it has only one minimum.

## Update rule (next lesson)
$$w = w - \alpha \frac{\partial J(w,b)}{\partial w}$$

$$b = b - \alpha \frac{\partial J(w,b)}{\partial b}$$

α is the learning rate (step size). Update w and b at the same time.
