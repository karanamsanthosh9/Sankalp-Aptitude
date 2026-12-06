# Mensuration

> Read this like a class: sketch the shape, mark its dimensions, and decide whether the question is about its boundary or the space it covers.

## 0. Start here: border or surface?

Imagine fencing a garden and then laying grass inside it. The fence follows the boundary, so it depends on perimeter; the grass covers the inside, so it depends on area. This distinction unlocks questions about triangles, quadrilaterals, circles, paths, wheels, and reshaped wire.

Start with a sketch and label the units. For a rectangle, increasing both sides increases the area faster than the perimeter: if each side doubles, the perimeter doubles but the area becomes four times as large. That is a useful sense check when a problem changes dimensions by a percentage.

## 1. Choose the question type

Questions on this topic fall into a few fixed types. Spot the type, then use that model.

| Type of question | Walkthrough |
|---|---|
| Scalene, right, and isosceles triangles | 1 |
| Equilateral triangles, inradius, and circumradius | 2 |
| Rectangles and squares (perimeter, area, diagonal) | 3 |
| Parallelograms and rhombuses | 4 |
| Trapeziums and parallel side relationships | 5 |
| Regular polygons (hexagon, octagon, interior/exterior angles) | 6 |
| Circles, semicircles, sectors, and segments | 7 |
| Pathways, borders, and cross roads in fields | 8 |
| Inscribed and circumscribed figures | 9 |
| Wheel rotations and distance covered | 10 |
| Wire bending and reshaping figures | 11 |
| Shaded regions and leaf/corner shapes | 12 |
| Percentage and ratio changes in dimensions | 13 |
| Costing of fencing, paving, turfing, and tiling | 14 |

## 2. Translate the wording

| Data you will see | What it means |
|---|---|
| "Sides $a, b, c$" | Use Heron's formula $s = \dfrac{a+b+c}{2}$ and $\text{Area} = \sqrt{s(s-a)(s-b)(s-c)}$ |
| "Equilateral triangle side $a$" | $\text{Area} = \dfrac{\sqrt{3}}{4}a^2$, Height $h = \dfrac{\sqrt{3}}{2}a$, $r = \dfrac{a}{2\sqrt{3}}$, $R = \dfrac{a}{\sqrt{3}}$ |
| "Diagonal of square $d$" | $\text{Side} = \dfrac{d}{\sqrt{2}}$, $\text{Area} = \dfrac{d^2}{2}$ |
| "Diagonals of rhombus $d_1, d_2$" | $\text{Area} = \dfrac{1}{2}d_1 d_2$, $\text{Side} = \sqrt{\left(\dfrac{d_1}{2}\right)^2 + \left(\dfrac{d_2}{2}\right)^2}$ |
| "Path of width $w$ outside/inside" | New dimensions are $L \pm 2w$ and $B \pm 2w$ |
| "Cross roads running through centre" | $\text{Area} = w(L + B - w)$ |
| "A wheel of radius $r$ rotates $N$ times" | $\text{Distance} = N \times 2\pi r$ |
| "Wire reshaped into another figure" | Perimeter remains constant across both shapes |
| "Radius/side increased by $x\%$" | Net area change $= 2x + \dfrac{x^2}{100}\%$ |

## 3. The core idea

- **Triangle area:** $\text{Area} = \dfrac{1}{2} \times \text{base} \times \text{height} = \sqrt{s(s-a)(s-b)(s-c)} = \dfrac{1}{2}ab\sin\theta$.
- **Circle standard relations:** Circumference $= 2\pi r$, Area $= \pi r^2$, Sector area $= \dfrac{\theta}{360^\circ} \times \pi r^2 = \dfrac{1}{2}lr$ where $l = \dfrac{\theta}{360^\circ} \times 2\pi r$.
- **Perimeter vs Area:** Perimeter scales linearly with dimension factor $k$; Area scales with $k^2$. Cost of fencing uses perimeter; cost of turfing/paving uses area.
- Standard exam convention takes $\pi = \dfrac{22}{7}$ unless specified otherwise.

## 4. Question-type walkthroughs

### Question type 1. Scalene, right, and isosceles triangles

**Idea:** Use base-height formula when height is known; use Heron's formula for three sides; use Pythagoras theorem for right and isosceles triangles.

**Example 1 (Heron's formula):** Find the area of a triangle with sides $13\text{ cm}$, $14\text{ cm}$, and $15\text{ cm}$.
- Semi-perimeter $s = \dfrac{13 + 14 + 15}{2} = 21\text{ cm}$.
- $\text{Area} = \sqrt{21(21-13)(21-14)(21-15)} = \sqrt{21 \times 8 \times 7 \times 6} = \sqrt{7056}$ = **84 $\text{cm}^2$**.

**Example 2 (Right triangle):** The hypotenuse of a right-angled triangle is $25\text{ cm}$ and one side is $24\text{ cm}$. Find its area.
- Other side $= \sqrt{25^2 - 24^2} = \sqrt{625 - 576} = \sqrt{49} = 7\text{ cm}$.
- $\text{Area} = \dfrac{1}{2} \times 24 \times 7$ = **84 $\text{cm}^2$**.

**Example 3 (Isosceles triangle):** An isosceles triangle has base $12\text{ cm}$ and equal sides of length $10\text{ cm}$. Find its area.
- Altitude bisects the base: $h = \sqrt{10^2 - 6^2} = \sqrt{100 - 36} = 8\text{ cm}$.
- $\text{Area} = \dfrac{1}{2} \times 12 \times 8$ = **48 $\text{cm}^2$**.

### Question type 2. Equilateral triangles

**Idea:** All sides equal $a$. Area $= \dfrac{\sqrt{3}}{4}a^2$, height $h = \dfrac{\sqrt{3}}{2}a$, inradius $r = \dfrac{a}{2\sqrt{3}}$, circumradius $R = \dfrac{a}{\sqrt{3}}$. Note $R = 2r$.

**Example 1:** Find the area and height of an equilateral triangle of side $12\text{ cm}$.
- $\text{Height} = \dfrac{\sqrt{3}}{2} \times 12$ = **$6\sqrt{3}\text{ cm}$**.
- $\text{Area} = \dfrac{\sqrt{3}}{4} \times 12^2$ = **$36\sqrt{3}\text{ cm}^2$**.

**Example 2:** The height of an equilateral triangle is $9\text{ cm}$. Find its area.
- $h = \dfrac{\sqrt{3}}{2}a = 9 \implies a = \dfrac{18}{\sqrt{3}} = 6\sqrt{3}\text{ cm}$.
- $\text{Area} = \dfrac{\sqrt{3}}{4} \times (6\sqrt{3})^2 = \dfrac{\sqrt{3}}{4} \times 108$ = **$27\sqrt{3}\text{ cm}^2$**.

**Example 3:** Find the ratio of the area of the circumcircle to that of the incircle of any equilateral triangle.
- $R : r = 2 : 1$, so ratio of areas $= R^2 : r^2 = 2^2 : 1^2$ = **4 : 1**.

### Question type 3. Rectangles and squares

**Idea:** Rectangle: Area $= L \times B$, Diagonal $d = \sqrt{L^2 + B^2}$. Square: Area $= a^2 = \dfrac{d^2}{2}$, Diagonal $d = a\sqrt{2}$.

**Example 1:** The ratio of length to breadth of a rectangle is $5:3$ and its perimeter is $64\text{ cm}$. Find its area and diagonal.
- $2(5x + 3x) = 64 \implies 16x = 64 \implies x = 4$.
- $L = 20\text{ cm}, B = 12\text{ cm}$. $\text{Area} = 20 \times 12$ = **240 $\text{cm}^2$**.
- $\text{Diagonal} = \sqrt{20^2 + 12^2} = \sqrt{544}$ = **$4\sqrt{34}\text{ cm}$**.

**Example 2:** The diagonal of a square is $10\text{ cm}$. Find its area and perimeter.
- $\text{Area} = \dfrac{d^2}{2} = \dfrac{100}{2}$ = **50 $\text{cm}^2$**.
- $\text{Side} = \dfrac{10}{\sqrt{2}} = 5\sqrt{2}\text{ cm}$. $\text{Perimeter} = 4 \times 5\sqrt{2}$ = **$20\sqrt{2}\text{ cm}$**.

### Question type 4. Parallelograms and rhombuses

**Idea:** Parallelogram: Area $= \text{base} \times \text{height}$. Rhombus: Area $= \dfrac{1}{2}d_1 d_2$, $4a^2 = d_1^2 + d_2^2$, diagonals bisect perpendicularly.

**Example 1:** A parallelogram has base $18\text{ cm}$ and corresponding altitude $11\text{ cm}$. Find its area.
- $\text{Area} = 18 \times 11$ = **198 $\text{cm}^2$**.

**Example 2:** The diagonals of a rhombus are $16\text{ cm}$ and $12\text{ cm}$. Find its area and perimeter.
- $\text{Area} = \dfrac{1}{2} \times 16 \times 12$ = **96 $\text{cm}^2$**.
- $\text{Side} = \sqrt{8^2 + 6^2} = 10\text{ cm}$. $\text{Perimeter} = 4 \times 10$ = **40 cm**.

### Question type 5. Trapeziums

**Idea:** Area $= \dfrac{1}{2}(a+b)h$, where $a, b$ are parallel sides and $h$ is perpendicular distance between them.

**Example 1:** Parallel sides of a trapezium are $14\text{ cm}$ and $20\text{ cm}$, and the distance between them is $8\text{ cm}$. Find its area.
- $\text{Area} = \dfrac{1}{2}(14 + 20) \times 8 = \dfrac{34 \times 8}{2}$ = **136 $\text{cm}^2$**.

**Example 2:** The area of a trapezium is $180\text{ cm}^2$ and its height is $9\text{ cm}$. If one parallel side is $6\text{ cm}$ longer than the other, find both parallel sides.
- $\dfrac{1}{2}(x + x + 6) \times 9 = 180 \implies 2x + 6 = 40 \implies 2x = 34 \implies x = 17\text{ cm}$.
- The parallel sides are **17 cm and 23 cm**.

### Question type 6. Regular polygons

**Idea:** For an $n$-sided regular polygon: each interior angle $= \dfrac{(n-2)\times 180^\circ}{n}$, each exterior angle $= \dfrac{360^\circ}{n}$. Regular hexagon area $= 6 \times \dfrac{\sqrt{3}}{4}a^2$.

**Example 1:** Find the area of a regular hexagon with side $6\text{ cm}$.
- $\text{Area} = 6 \times \dfrac{\sqrt{3}}{4} \times 6^2 = 6 \times 9\sqrt{3}$ = **$54\sqrt{3}\text{ cm}^2$**.

**Example 2:** If each interior angle of a regular polygon is $140^\circ$, find the number of sides.
- Exterior angle $= 180^\circ - 140^\circ = 40^\circ$.
- Number of sides $n = \dfrac{360^\circ}{40^\circ}$ = **9 sides**.

### Question type 7. Circles, semicircles, sectors, and segments

**Idea:** Circle: $C = 2\pi r$, $A = \pi r^2$. Semicircle: Perimeter $= \pi r + 2r = \dfrac{36}{7}r$ (when $\pi=\dfrac{22}{7}$), $A = \dfrac{1}{2}\pi r^2$. Sector: $l = \dfrac{\theta}{360^\circ} \times 2\pi r$, $A = \dfrac{\theta}{360^\circ}\pi r^2$.

**Example 1:** Find the area and circumference of a circle of diameter $28\text{ cm}$.
- Radius $r = 14\text{ cm}$.
- $\text{Circumference} = 2 \times \dfrac{22}{7} \times 14$ = **88 cm**.
- $\text{Area} = \dfrac{22}{7} \times 14^2$ = **616 $\text{cm}^2$**.

**Example 2:** Find the perimeter and area of a semicircle of radius $14\text{ cm}$.
- $\text{Perimeter} = \pi r + 2r = \left(\dfrac{22}{7} \times 14\right) + 28 = 44 + 28$ = **72 cm**.
- $\text{Area} = \dfrac{1}{2} \times \dfrac{22}{7} \times 14^2$ = **308 $\text{cm}^2$**.

**Example 3:** A sector has radius $21\text{ cm}$ and central angle $60^\circ$. Find its arc length and area.
- $\text{Arc length} = \dfrac{60}{360} \times 2 \times \dfrac{22}{7} \times 21 = \dfrac{1}{6} \times 132$ = **22 cm**.
- $\text{Area} = \dfrac{60}{360} \times \dfrac{22}{7} \times 21^2 = \dfrac{1}{6} \times 1386$ = **231 $\text{cm}^2$**.

### Question type 8. Pathways and borders

**Idea:** Outside path: $(L + 2w)(B + 2w) - LB$. Inside path: $LB - (L - 2w)(B - 2w)$. Cross paths through centre: $w(L + B - w)$. Circular ring: $\pi(R^2 - r^2) = \pi(R - r)(R + r)$.

**Example 1 (Outside path):** A rectangular lawn $40\text{ m} \times 30\text{ m}$ is surrounded by a path of uniform width $2.5\text{ m}$. Find the area of the path.
- Outer length $= 40 + 2(2.5) = 45\text{ m}$, Outer breadth $= 30 + 2(2.5) = 35\text{ m}$.
- $\text{Path area} = (45 \times 35) - (40 \times 30) = 1575 - 1200$ = **375 $\text{m}^2$**.

**Example 2 (Cross paths):** A park $60\text{ m} \times 40\text{ m}$ has two cross roads of width $2\text{ m}$ running through the centre parallel to the sides. Find the area of the roads.
- $\text{Area} = w(L + B - w) = 2(60 + 40 - 2) = 2 \times 98$ = **196 $\text{m}^2$**.

### Question type 9. Inscribed and circumscribed figures

**Idea:** Incircle radius of right triangle: $r = \dfrac{a + b - c}{2}$. Circumradius of right triangle: $R = \dfrac{c}{2}$. Square in circle of radius $R$: side $= R\sqrt{2}$. Circle in square of side $a$: radius $= \dfrac{a}{2}$.

**Example 1:** A right-angled triangle has legs $6\text{ cm}$ and $8\text{ cm}$. Find its inradius and circumradius.
- Hypotenuse $c = \sqrt{6^2 + 8^2} = 10\text{ cm}$.
- $\text{Inradius } r = \dfrac{6 + 8 - 10}{2}$ = **2 cm**.
- $\text{Circumradius } R = \dfrac{10}{2}$ = **5 cm**.

**Example 2:** A circle is inscribed in a square of side $14\text{ cm}$. Find the area enclosed between the square and the circle.
- $\text{Radius of circle} = \dfrac{14}{2} = 7\text{ cm}$.
- $\text{Area of square} = 14^2 = 196\text{ cm}^2$. $\text{Area of circle} = \dfrac{22}{7} \times 7^2 = 154\text{ cm}^2$.
- $\text{Remaining area} = 196 - 154$ = **42 $\text{cm}^2$**.

### Question type 10. Revolutions of wheels

**Idea:** Distance covered in $N$ revolutions $= N \times (2\pi r)$. Number of revolutions $N = \dfrac{\text{Total distance}}{\text{Circumference}}$.

**Example 1:** A wheel of radius $35\text{ cm}$ makes $500$ revolutions. Find the distance traveled in metres.
- $\text{Circumference} = 2 \times \dfrac{22}{7} \times 35 = 220\text{ cm} = 2.2\text{ m}$.
- $\text{Distance} = 500 \times 2.2$ = **1100 m** (or **1.1 km**).

**Example 2:** A bicycle wheel makes $5000$ revolutions to cover $33\text{ km}$. Find its diameter.
- $\text{Distance per revolution} = \dfrac{33000\text{ m}}{5000} = 6.6\text{ m} = 660\text{ cm}$.
- $\pi d = 660 \implies \dfrac{22}{7}d = 660 \implies d = \dfrac{660 \times 7}{22}$ = **210 cm**.

### Question type 11. Wire bending and reshaping

**Idea:** When a wire is bent from one shape to another, the perimeter remains constant.

**Example 1:** A wire is bent into a circle enclosing an area of $616\text{ cm}^2$. If the same wire is bent into a square, find the area of the square.
- $\pi r^2 = 616 \implies \dfrac{22}{7}r^2 = 616 \implies r^2 = 196 \implies r = 14\text{ cm}$.
- $\text{Length of wire} = 2\pi r = 2 \times \dfrac{22}{7} \times 14 = 88\text{ cm}$.
- $\text{Side of square} = \dfrac{88}{4} = 22\text{ cm}$. $\text{Area of square} = 22^2$ = **484 $\text{cm}^2$**.

**Example 2:** An equilateral triangle made of wire has side $22\text{ cm}$. If it is rebent into a circle, find the circle's radius and area.
- $\text{Length of wire} = 3 \times 22 = 66\text{ cm}$.
- $2 \times \dfrac{22}{7} \times r = 66 \implies r = \dfrac{66 \times 7}{44}$ = **10.5 cm**.
- $\text{Area} = \dfrac{22}{7} \times 10.5^2$ = **346.5 $\text{cm}^2$**.

### Question type 12. Shaded regions and leaf shapes

**Idea:** Space between 4 touching circles of radius $r$: $\text{Area} = (2r)^2 - \pi r^2 = \left(4 - \dfrac{22}{7}\right)r^2 = \dfrac{6}{7}r^2$. Leaf shape between two quadrants in square of side $a$: $\text{Area} = \dfrac{4}{7}a^2$.

**Example 1:** Four equal coins of radius $7\text{ cm}$ are placed touching each other. Find the area enclosed between them.
- $\text{Area} = \dfrac{6}{7}r^2 = \dfrac{6}{7} \times 7^2$ = **42 $\text{cm}^2$**.

**Example 2:** Find the area of the leaf-shaped region enclosed by arcs of two opposite quadrants in a square of side $14\text{ cm}$.
- $\text{Area} = \dfrac{4}{7}a^2 = \dfrac{4}{7} \times 14^2 = \dfrac{4}{7} \times 196$ = **112 $\text{cm}^2$**.

### Question type 13. Percentage and ratio changes in dimensions

**Idea:** Net percentage change in area when dimensions change by $x\%$ and $y\%$: $\Delta A = \left(x + y + \dfrac{xy}{100}\right)\%$. For circles and squares with change $x\%$: $\Delta A = \left(2x + \dfrac{x^2}{100}\right)\%$.

**Example 1:** If the length of a rectangle increases by $20\%$ and breadth increases by $10\%$, find the percentage increase in area.
- $\Delta A = 20 + 10 + \dfrac{20 \times 10}{100} = 30 + 2$ = **32% increase**.

**Example 2:** If the radius of a circle increases by $50\%$, find the percentage increase in its area.
- $\Delta A = 2(50) + \dfrac{50^2}{100} = 100 + 25$ = **125% increase**.

**Example 3:** If the length of a rectangle increases by $25\%$, by what percentage must breadth decrease so area remains constant?
- $\text{Decrease} = \dfrac{25}{100 + 25} \times 100 = \dfrac{25}{125} \times 100$ = **20%**.

### Question type 14. Cost of fencing, flooring, turfing, and tiling

**Idea:** Fencing cost $= \text{Perimeter} \times \text{Rate per metre}$. Turfing/paving/tiling cost $= \text{Area} \times \text{Rate per unit area}$.

**Example 1:** A rectangular plot is $50\text{ m}$ long and $30\text{ m}$ wide. Find the cost of fencing it at Rs $15$ per metre.
- $\text{Perimeter} = 2(50 + 30) = 160\text{ m}$.
- $\text{Cost} = 160 \times 15$ = **Rs 2400**.

**Example 2:** A circular ground has radius $28\text{ m}$. Find the cost of turfing it at Rs $5$ per square metre.
- $\text{Area} = \dfrac{22}{7} \times 28^2 = \dfrac{22}{7} \times 784 = 2464\text{ m}^2$.
- $\text{Cost} = 2464 \times 5$ = **Rs 12320**.

## 5. Before you practise

**Your turn:** A square has side 5 cm. If its side doubles, what happens to its perimeter and area?

**Think it through:** Originally the perimeter is $4\times5=20$ cm and area is $5^2=25$ cm$^2$. With side 10 cm they become 40 cm and 100 cm$^2$: perimeter doubles, while area becomes four times as large.

### Quick revision

- Perimeter measures the boundary; area measures the flat region inside.
- Use perpendicular height—not a sloping side—in base-height area formulas.
- For a path or border, subtract the inner area from the outer area.
- Keep linear units (cm) separate from square units (cm$^2$).

### Common mistakes

1. Confusing radius and diameter.
2. Using the triangle’s sloping side as its height.
3. Including an internal boundary in a fencing or shaded-area question when it is not part of the requested region.
4. Adding overlapping road areas twice.
5. Applying a length percentage directly to area; area changes with the square of the scale factor.

## 6. Practice

1. Find the area of a right-angled triangle whose sides containing the right angle are $9\text{ cm}$ and $12\text{ cm}$.
2. A triangle has sides $11\text{ cm}$, $13\text{ cm}$, and $20\text{ cm}$. Find its area.
3. An isosceles triangle has perimeter $32\text{ cm}$ and base $12\text{ cm}$. Find its area.
4. Find the area of an equilateral triangle whose side is $8\text{ cm}$.
5. The area of an equilateral triangle is $36\sqrt{3}\text{ cm}^2$. Find its perimeter.
6. The inradius of an equilateral triangle is $2\sqrt{3}\text{ cm}$. Find the side of the triangle.
7. The area of a square is $289\text{ cm}^2$. Find the length of its diagonal.
8. The perimeter of a rectangle is $50\text{ cm}$ and its length and breadth are in the ratio $3:2$. Find its area.
9. A rectangular hall is $15\text{ m}$ long and $12\text{ m}$ wide. What is the length of the longest rod that can be placed flat on the floor?
10. The diagonals of a rhombus are $24\text{ cm}$ and $10\text{ cm}$. Find its perimeter.
11. The perimeter of a rhombus is $40\text{ cm}$ and one of its diagonals is $12\text{ cm}$. Find its area.
12. The adjacent sides of a parallelogram are $15\text{ cm}$ and $10\text{ cm}$. If the distance between the $15\text{ cm}$ sides is $6\text{ cm}$, find the distance between the $10\text{ cm}$ sides.
13. Parallel sides of a trapezium are $18\text{ cm}$ and $12\text{ cm}$, and its height is $7\text{ cm}$. Find its area.
14. The area of a trapezium is $250\text{ cm}^2$ and its height is $10\text{ cm}$. If the parallel sides are in the ratio $3:2$, find the shorter parallel side.
15. Find the area of a regular hexagon whose perimeter is $36\text{ cm}$.
16. If each interior angle of a regular polygon is $150^\circ$, find its number of sides.
17. The circumference of a circular plot is $132\text{ cm}$. Find its area. (Take $\pi = \dfrac{22}{7}$)
18. The perimeter of a semicircular plate is $36\text{ cm}$. Find its diameter. (Take $\pi = \dfrac{22}{7}$)
19. A sector of a circle of radius $14\text{ cm}$ has a central angle of $45^\circ$. Find its area. (Take $\pi = \dfrac{22}{7}$)
20. A square garden of side $20\text{ m}$ has a $2\text{ m}$ wide gravel walk running all around inside it. Find the area of the gravel walk.
21. A rectangular park $50\text{ m} \times 30\text{ m}$ has two perpendicular roads $3\text{ m}$ wide passing through its centre parallel to the sides. Find the area of the roads.
22. Find the inradius of a right triangle with sides $8\text{ cm}$, $15\text{ cm}$, and $17\text{ cm}$.
23. Find the area of the circle circumscribing a square of side $14\text{ cm}$. (Take $\pi = \dfrac{22}{7}$)
24. A wheel has diameter $70\text{ cm}$. How many metres does it travel in $250$ complete revolutions? (Take $\pi = \dfrac{22}{7}$)
25. A wheel covers a distance of $88\text{ km}$ in $1000$ revolutions. Find the radius of the wheel. (Take $\pi = \dfrac{22}{7}$)
26. A wire when bent in the form of a square encloses an area of $121\text{ cm}^2$. If the same wire is bent into a circle, find the area enclosed. (Take $\pi = \dfrac{22}{7}$)
27. A circular wire of radius $28\text{ cm}$ is cut and bent into a rectangle whose length and breadth are in the ratio $6:5$. Find the area of the rectangle. (Take $\pi = \dfrac{22}{7}$)
28. Find the area of the leaf-shaped region between two quarter circles in a square of side $7\text{ cm}$. (Take $\pi = \dfrac{22}{7}$)
29. Four identical circles each of radius $14\text{ cm}$ touch each other externally. Find the area of the space enclosed between them. (Take $\pi = \dfrac{22}{7}$)
30. The length of a rectangle is increased by $30\%$ and its breadth is decreased by $20\%$. Find the net percentage change in its area.
31. If the radius of a circle is decreased by $10\%$, find the percentage decrease in its area.
32. Find the cost of paving a $7\text{ m}$ wide circular path around a circular lawn of radius $14\text{ m}$ at Rs $10$ per square metre. (Take $\pi = \dfrac{22}{7}$)

## Answers

| Q | Answer | Key step |
|---|---|---|
| 1 | 54 $\text{cm}^2$ | Right-angled: $\frac{1}{2} \times 9 \times 12 = 54$ |
| 2 | 66 $\text{cm}^2$ | $s = 22$, $\sqrt{22 \times 11 \times 9 \times 2} = \sqrt{4356} = 66$ |
| 3 | 48 $\text{cm}^2$ | Equal sides $= 10$, $h = \sqrt{100-36} = 8$, $\frac{1}{2} \times 12 \times 8 = 48$ |
| 4 | $16\sqrt{3}\text{ cm}^2$ | $\frac{\sqrt{3}}{4} \times 8^2 = 16\sqrt{3}$ |
| 5 | 36 cm | $a^2 = 144 \implies a = 12$, perimeter $= 3 \times 12 = 36$ |
| 6 | 12 cm | $r = \frac{a}{2\sqrt{3}} \implies a = 2\sqrt{3} \times 2\sqrt{3} = 12$ |
| 7 | $17\sqrt{2}\text{ cm}$ | $\text{Side} = \sqrt{289} = 17$, $\text{diagonal} = 17\sqrt{2}$ |
| 8 | 150 $\text{cm}^2$ | $2(3x+2x) = 50 \implies x = 5$, $L=15, B=10$, $\text{area} = 15 \times 10 = 150$ |
| 9 | $3\sqrt{41}\text{ m}$ | $\text{Diagonal} = \sqrt{15^2 + 12^2} = \sqrt{369} = 3\sqrt{41}$ |
| 10 | 52 cm | $\text{Side} = \sqrt{12^2 + 5^2} = 13$, $\text{perimeter} = 4 \times 13 = 52$ |
| 11 | 96 $\text{cm}^2$ | $\text{Side} = 10$, $\text{half } d_2 = \sqrt{100-36} = 8 \implies d_2 = 16$, $\text{area} = \frac{1}{2} \times 12 \times 16 = 96$ |
| 12 | 9 cm | $\text{Area} = 15 \times 6 = 90$, height on $10\text{ cm}$ side $= \frac{90}{10} = 9$ |
| 13 | 105 $\text{cm}^2$ | $\frac{1}{2} \times (18 + 12) \times 7 = 105$ |
| 14 | 20 cm | Sum of parallel sides $= \frac{250 \times 2}{10} = 50$, ratio $3:2 \implies 30$ and $20$ |
| 15 | $54\sqrt{3}\text{ cm}^2$ | $\text{Side} = \frac{36}{6} = 6$, $\text{area} = 6 \times \frac{\sqrt{3}}{4} \times 36 = 54\sqrt{3}$ |
| 16 | 12 | $\text{Exterior angle} = 180^\circ - 150^\circ = 30^\circ$, sides $= \frac{360^\circ}{30^\circ} = 12$ |
| 17 | 1386 $\text{cm}^2$ | $2 \times \frac{22}{7} \times r = 132 \implies r = 21$, $\text{area} = \frac{22}{7} \times 21^2 = 1386$ |
| 18 | 14 cm | $r\left(\frac{22}{7} + 2\right) = 36 \implies r\left(\frac{36}{7}\right) = 36 \implies r = 7$, diameter $= 14$ |
| 19 | 77 $\text{cm}^2$ | $\frac{45}{360} \times \frac{22}{7} \times 14^2 = \frac{1}{8} \times 616 = 77$ |
| 20 | 144 $\text{m}^2$ | $\text{Outer} = 20^2 = 400$, $\text{inner side} = 16 \implies \text{inner} = 256$, path $= 400 - 256 = 144$ |
| 21 | 231 $\text{m}^2$ | $w(L + B - w) = 3(50 + 30 - 3) = 3 \times 77 = 231$ |
| 22 | 3 cm | $r = \frac{a + b - c}{2} = \frac{8 + 15 - 17}{2} = 3$ |
| 23 | 308 $\text{cm}^2$ | $R = \frac{14}{\sqrt{2}}$, $R^2 = 98$, $\text{area} = \frac{22}{7} \times 98 = 308$ |
| 24 | 550 m | $\text{Circumference} = \frac{22}{7} \times 0.7 = 2.2\text{ m}$, distance $= 250 \times 2.2 = 550$ |
| 25 | 14 m | $\text{Circumference} = \frac{88000}{1000} = 88\text{ m}$, $2 \times \frac{22}{7} \times r = 88 \implies r = 14$ |
| 26 | 154 $\text{cm}^2$ | $\text{Side} = 11 \implies \text{perimeter} = 44$, $2\pi r = 44 \implies r = 7$, $\text{area} = \frac{22}{7} \times 49 = 154$ |
| 27 | 1920 $\text{cm}^2$ | $\text{Perimeter} = 2 \times \frac{22}{7} \times 28 = 176$, $2(6x+5x) = 176 \implies x = 8$, area $= 48 \times 40 = 1920$ |
| 28 | 28 $\text{cm}^2$ | $\text{Leaf area} = \frac{4}{7} \times a^2 = \frac{4}{7} \times 49 = 28$ |
| 29 | 168 $\text{cm}^2$ | $\text{Enclosed area} = \frac{6}{7} \times r^2 = \frac{6}{7} \times 196 = 168$ |
| 30 | 4% increase | $30 - 20 - \frac{30 \times 20}{100} = 10 - 6 = +4\%$ |
| 31 | 19% decrease | $-10 - 10 + \frac{(-10)(-10)}{100} = -20 + 1 = -19\%$ |
| 32 | Rs 7700 | $\text{Outer } R = 21$, path area $= \frac{22}{7}(21^2 - 14^2) = 770\text{ m}^2$, cost $= 770 \times 10 = 7700$ |


---

## Combined chapter continuation

> Read this like a class: picture the solid you are measuring, and ask whether you need what it holds or what must be covered.

## 0. Start here: inside or outside?

A box has a volume—the space inside it—and a surface area—the material needed to cover it. A water tank question may ask how much it holds; a painting question asks for surface area. This chapter uses the same distinction for cubes, cylinders, cones, spheres, and combinations of solids.

Sketch the solid and mark its dimensions before choosing a formula. Volume uses cubic units; area uses square units. As a sense check, doubling every length makes a solid’s volume eight times as large, because $2^3=8$, while each surface area becomes four times as large.

## 1. Choose the question type

Questions on this topic fall into a few fixed types. Spot the type, then use that model.

| Type of question | Walkthrough |
|---|---|
| Cube (volume, surface areas, space diagonal) | 1 |
| Cuboid and longest rod in a room | 2 |
| Right circular cylinder (solid and hollow) | 3 |
| Right circular cone (slant height, volume, areas) | 4 |
| Sphere and hemisphere (solid and hollow) | 5 |
| Frustum of a right circular cone | 6 |
| Right prism and right pyramid | 7 |
| Regular tetrahedron | 8 |
| Melting, recasting, and reshaping of solids | 9 |
| Combination and composite solids (tents, toys, capsules) | 10 |
| Cutting, slicing, and ratio of divided solids | 11 |
| Water flow through pipes and cylindrical/rectangular tanks | 12 |
| Immersion of solid objects in liquids and level rise | 13 |
| Percentage and ratio changes in 3D dimensions | 14 |

## 2. Translate the wording

| Data you will see | What it means |
|---|---|
| "Diagonal of a cube is $d$" | Side $a = \dfrac{d}{\sqrt{3}}$ |
| "Longest rod that fits in a room $l \times b \times h$" | Space diagonal $d = \sqrt{l^2 + b^2 + h^2}$ |
| "Area of 4 walls of a room" | Lateral surface area $= 2(l + b)h$ |
| "Slant height of cone $l$" | $l = \sqrt{r^2 + h^2}$, $\text{CSA} = \pi r l$ |
| "Hollow cylinder inner radius $r$, outer $R$" | Volume $= \pi(R^2 - r^2)h$, $\text{TSA} = 2\pi(R+r)h + 2\pi(R^2-r^2)$ |
| "Frustum of height $h$, radii $R$ and $r$" | Slant height $l = \sqrt{h^2 + (R-r)^2}$, $V = \dfrac{1}{3}\pi h (R^2 + r^2 + Rr)$ |
| "Solid melted and recast into another" | Total volume remains unchanged ($V_1 = V_2$) |
| "Water flows at speed $v$ through pipe radius $r$" | Volume per second $= \pi r^2 v$ |
| "Solid immersed into liquid in container" | $\text{Base area of container} \times \text{Rise in level} = \text{Volume of solid}$ |

## 3. The core idea

- **Volume:** Space occupied. Cube $= a^3$, Cuboid $= lbh$, Cylinder $= \pi r^2 h$, Cone $= \dfrac{1}{3}\pi r^2 h$, Sphere $= \dfrac{4}{3}\pi r^3$, Hemisphere $= \dfrac{2}{3}\pi r^3$.
- **Surface areas:** Curved/Lateral Surface Area (CSA/LSA) covers the sides only. Total Surface Area (TSA) includes top and bottom bases: $\text{TSA} = \text{CSA} + \text{Base areas}$.
- **Prism and Pyramid rule:** Prism volume $= \text{Base area} \times h$. Pyramid volume $= \dfrac{1}{3} \times \text{Base area} \times h$.
- When melting or recasting, mass and volume are conserved: $N \times V_{\text{small}} = V_{\text{large}}$. Standard convention takes $\pi = \dfrac{22}{7}$.

## 4. Question-type walkthroughs

### Question type 1. Cube

**Idea:** Side $a$. Volume $V = a^3$, $\text{LSA} = 4a^2$, $\text{TSA} = 6a^2$, Space diagonal $d = a\sqrt{3}$.

**Example 1:** Find the volume, TSA, and space diagonal of a cube of edge $6\text{ cm}$.
- $\text{Volume} = 6^3$ = **216 $\text{cm}^3$**.
- $\text{TSA} = 6 \times 6^2 = 6 \times 36$ = **216 $\text{cm}^2$**.
- $\text{Diagonal} = 6\sqrt{3}$ = **$6\sqrt{3}\text{ cm}$**.

**Example 2:** The diagonal of a cube is $8\sqrt{3}\text{ cm}$. Find its volume and total surface area.
- $a\sqrt{3} = 8\sqrt{3} \implies a = 8\text{ cm}$.
- $\text{Volume} = 8^3$ = **512 $\text{cm}^3$**.
- $\text{TSA} = 6 \times 8^2 = 6 \times 64$ = **384 $\text{cm}^2$**.

### Question type 2. Cuboid

**Idea:** Dimensions $l, b, h$. Volume $V = lbh$, $\text{TSA} = 2(lb + bh + hl)$, Area of 4 walls $= 2(l + b)h$, Space diagonal $d = \sqrt{l^2 + b^2 + h^2}$.

**Example 1:** A cuboid has length $10\text{ cm}$, breadth $8\text{ cm}$, and height $6\text{ cm}$. Find its volume, TSA, and space diagonal.
- $\text{Volume} = 10 \times 8 \times 6$ = **480 $\text{cm}^3$**.
- $\text{TSA} = 2(10 \times 8 + 8 \times 6 + 10 \times 6) = 2(80 + 48 + 60) = 2(188)$ = **376 $\text{cm}^2$**.
- $\text{Diagonal} = \sqrt{10^2 + 8^2 + 6^2} = \sqrt{100 + 64 + 36} = \sqrt{200}$ = **$10\sqrt{2}\text{ cm}$**.

**Example 2:** Find the length of the longest rod that can be placed in a room $12\text{ m}$ long, $9\text{ m}$ broad, and $8\text{ m}$ high.
- $\text{Longest rod} = \sqrt{12^2 + 9^2 + 8^2} = \sqrt{144 + 81 + 64} = \sqrt{289}$ = **17 m**.

### Question type 3. Right circular cylinder

**Idea:** Solid cylinder: $V = \pi r^2 h$, $\text{CSA} = 2\pi rh$, $\text{TSA} = 2\pi r(r + h)$. Hollow cylinder: $V = \pi(R^2 - r^2)h$.

**Example 1:** A cylinder has base radius $7\text{ cm}$ and height $10\text{ cm}$. Find its volume, CSA, and TSA.
- $\text{Volume} = \dfrac{22}{7} \times 7^2 \times 10 = 154 \times 10$ = **1540 $\text{cm}^3$**.
- $\text{CSA} = 2 \times \dfrac{22}{7} \times 7 \times 10$ = **440 $\text{cm}^2$**.
- $\text{TSA} = 2 \times \dfrac{22}{7} \times 7 \times (7 + 10) = 44 \times 17$ = **748 $\text{cm}^2$**.

**Example 2:** A hollow iron pipe is $14\text{ cm}$ long. Its outer and inner diameters are $20\text{ cm}$ and $16\text{ cm}$ respectively. Find the volume of iron in the pipe.
- Outer radius $R = 10\text{ cm}$, Inner radius $r = 8\text{ cm}$.
- $\text{Volume} = \dfrac{22}{7}(10^2 - 8^2) \times 14 = \dfrac{22}{7} \times 36 \times 14 = 22 \times 36 \times 2$ = **1584 $\text{cm}^3$**.

### Question type 4. Right circular cone

**Idea:** Slant height $l = \sqrt{r^2 + h^2}$. Volume $V = \dfrac{1}{3}\pi r^2 h$, $\text{CSA} = \pi r l$, $\text{TSA} = \pi r(r + l)$.

**Example 1:** A cone has base radius $7\text{ cm}$ and height $24\text{ cm}$. Find its slant height, volume, CSA, and TSA.
- Slant height $l = \sqrt{7^2 + 24^2} = \sqrt{49 + 576} = 25\text{ cm}$.
- $\text{Volume} = \dfrac{1}{3} \times \dfrac{22}{7} \times 7^2 \times 24 = \dfrac{1}{3} \times 154 \times 24$ = **1232 $\text{cm}^3$**.
- $\text{CSA} = \dfrac{22}{7} \times 7 \times 25$ = **550 $\text{cm}^2$**.
- $\text{TSA} = \dfrac{22}{7} \times 7 \times (7 + 25) = 22 \times 32$ = **704 $\text{cm}^2$**.

### Question type 5. Sphere and hemisphere

**Idea:** Sphere: Volume $V = \dfrac{4}{3}\pi r^3$, $\text{Surface Area} = 4\pi r^2$. Solid hemisphere: Volume $V = \dfrac{2}{3}\pi r^3$, $\text{CSA} = 2\pi r^2$, $\text{TSA} = 3\pi r^2$.

**Example 1:** Find the volume and surface area of a sphere of radius $21\text{ cm}$.
- $\text{Volume} = \dfrac{4}{3} \times \dfrac{22}{7} \times 21^3 = 4 \times 22 \times 441$ = **38808 $\text{cm}^3$**.
- $\text{Surface Area} = 4 \times \dfrac{22}{7} \times 21^2 = 4 \times 1386$ = **5544 $\text{cm}^2$**.

**Example 2:** Find the CSA and TSA of a solid hemisphere of radius $7\text{ cm}$.
- $\text{CSA} = 2 \times \dfrac{22}{7} \times 7^2$ = **308 $\text{cm}^2$**.
- $\text{TSA} = 3 \times \dfrac{22}{7} \times 7^2 = 3 \times 154$ = **462 $\text{cm}^2$**.

### Question type 6. Frustum of a cone

**Idea:** Radii $R$ and $r$, vertical height $h$. Slant height $l = \sqrt{h^2 + (R-r)^2}$, Volume $V = \dfrac{1}{3}\pi h (R^2 + r^2 + Rr)$, $\text{CSA} = \pi(R + r)l$.

**Example 1:** A bucket in the shape of a frustum of a cone has circular top radius $10\text{ cm}$, bottom radius $4\text{ cm}$, and vertical height $8\text{ cm}$. Find its slant height and CSA.
- Slant height $l = \sqrt{8^2 + (10 - 4)^2} = \sqrt{64 + 36}$ = **10 cm**.
- $\text{CSA} = \dfrac{22}{7} \times (10 + 4) \times 10 = \dfrac{22}{7} \times 14 \times 10$ = **440 $\text{cm}^2$**.

### Question type 7. Right prism and right pyramid

**Idea:** Prism: Volume $= \text{Base Area} \times h$, $\text{LSA} = \text{Base Perimeter} \times h$, $\text{TSA} = \text{LSA} + 2(\text{Base Area})$. Pyramid: Volume $= \dfrac{1}{3} \times \text{Base Area} \times h$, $\text{LSA} = \dfrac{1}{2} \times \text{Base Perimeter} \times \text{Slant Height}$.

**Example 1 (Prism):** The base of a right prism is an equilateral triangle of side $6\text{ cm}$ and its height is $10\text{ cm}$. Find its volume and LSA.
- $\text{Base Area} = \dfrac{\sqrt{3}}{4} \times 6^2 = 9\sqrt{3}\text{ cm}^2$.
- $\text{Volume} = 9\sqrt{3} \times 10$ = **$90\sqrt{3}\text{ cm}^3$**.
- $\text{LSA} = (3 \times 6) \times 10$ = **180 $\text{cm}^2$**.

**Example 2 (Pyramid):** A right pyramid has a square base of side $10\text{ cm}$ and vertical height $12\text{ cm}$. Find its slant height, volume, and TSA.
- Slant height $l = \sqrt{12^2 + 5^2} = \sqrt{144 + 25} = 13\text{ cm}$.
- $\text{Volume} = \dfrac{1}{3} \times 10^2 \times 12$ = **400 $\text{cm}^3$**.
- $\text{LSA} = \dfrac{1}{2} \times (4 \times 10) \times 13 = 260\text{ cm}^2$. $\text{TSA} = 260 + 100$ = **360 $\text{cm}^2$**.

### Question type 8. Regular tetrahedron

**Idea:** A pyramid with 4 congruent equilateral triangular faces of side $a$. Volume $V = \dfrac{\sqrt{2}}{12}a^3$, $\text{TSA} = \sqrt{3}a^2$, Height $h = \sqrt{\dfrac{2}{3}}a$.

**Example 1:** Find the volume and TSA of a regular tetrahedron of edge $6\text{ cm}$.
- $\text{Volume} = \dfrac{\sqrt{2}}{12} \times 6^3 = \dfrac{\sqrt{2} \times 216}{12}$ = **$18\sqrt{2}\text{ cm}^3$**.
- $\text{TSA} = \sqrt{3} \times 6^2$ = **$36\sqrt{3}\text{ cm}^2$**.

### Question type 9. Melting, recasting, and reshaping

**Idea:** When solids are melted and recast, total volume remains constant: $\sum V_{\text{initial}} = \sum V_{\text{final}}$.

**Example 1:** Three metallic solid spheres of radii $3\text{ cm}$, $4\text{ cm}$, and $5\text{ cm}$ are melted into a single solid sphere. Find the radius of the resulting sphere.
- $R^3 = 3^3 + 4^3 + 5^3 = 27 + 64 + 125 = 216 \implies R$ = **6 cm**.

**Example 2:** A solid metallic cone of radius $6\text{ cm}$ and height $24\text{ cm}$ is melted and recast into small solid spheres of radius $3\text{ cm}$. Find the number of spheres formed.
- $\text{Number } N = \dfrac{\frac{1}{3}\pi \times 6^2 \times 24}{\frac{4}{3}\pi \times 3^3} = \dfrac{36 \times 24}{4 \times 27} = \dfrac{864}{108}$ = **8 spheres**.

### Question type 10. Composite solids

**Idea:** Add volumes of individual components; for surface area, sum only the exposed/outer surfaces.

**Example 1:** A circus tent consists of a cylindrical base of radius $14\text{ m}$ and height $3\text{ m}$, surmounted by a conical roof with slant height $10\text{ m}$. Find the total canvas required.
- $\text{Canvas} = \text{CSA(Cylinder)} + \text{CSA(Cone)} = 2\pi rh + \pi r l = \pi r (2h + l)$.
- $\text{Area} = \dfrac{22}{7} \times 14 \times (2 \times 3 + 10) = 44 \times 16$ = **704 $\text{m}^2$**.

### Question type 11. Cutting and slicing solids

**Idea:** Cutting adds new exposed faces to the surface area. For similar sections (like cones cut parallel to base), volume scales as the cube of linear scale factor: $\dfrac{V_1}{V_2} = \left(\dfrac{h_1}{h_2}\right)^3$.

**Example 1:** A solid sphere of radius $7\text{ cm}$ is cut into two equal hemispheres. Find the increase in total surface area.
- Two new circular base faces are created, each of area $\pi r^2$.
- $\text{Increase in TSA} = 2\pi r^2 = 2 \times \dfrac{22}{7} \times 7^2$ = **308 $\text{cm}^2$**.

**Example 2:** A cone of height $H$ is cut into two parts by a plane parallel to its base at midpoint $\dfrac{H}{2}$. Find the ratio of the volume of the smaller top cone to that of the lower frustum.
- $\dfrac{V_{\text{top}}}{V_{\text{full}}} = \left(\dfrac{1}{2}\right)^3 = \dfrac{1}{8}$.
- $V_{\text{frustum}} = 8 - 1 = 7$. Ratio $V_{\text{top}} : V_{\text{frustum}}$ = **1 : 7**.

### Question type 12. Water flow through pipes

**Idea:** Volume of water discharged in time $t = \text{Cross-sectional Area} \times \text{Speed} \times t$. Equate this to $\text{Tank Base Area} \times \text{Rise in Height}$.

**Example 1:** Water flows through a cylindrical pipe of internal diameter $2\text{ cm}$ at $70\text{ cm/s}$ into a cylindrical tank of base radius $40\text{ cm}$. Find the rise in water level in $30\text{ minutes}$.
- Pipe radius $r = 1\text{ cm}$, Time $= 30 \times 60 = 1800\text{ s}$.
- Volume delivered $= \pi \times 1^2 \times (70 \times 1800) = 126000\pi\text{ cm}^3$.
- Tank volume $= \pi \times 40^2 \times H = 1600\pi H$.
- $1600\pi H = 126000\pi \implies H = \dfrac{126000}{1600}$ = **78.75 cm**.

### Question type 13. Immersion of objects in liquids

**Idea:** Volume of submerged object = Volume of displaced liquid $= \text{Base Area of container} \times \text{Rise in level}$.

**Example 1:** A solid sphere of radius $6\text{ cm}$ is dropped into a cylindrical vessel of radius $12\text{ cm}$ containing water. Find the rise in water level.
- $\text{Volume of sphere} = \dfrac{4}{3}\pi \times 6^3 = \dfrac{4}{3}\pi \times 216 = 288\pi\text{ cm}^3$.
- $\text{Base area of vessel} = \pi \times 12^2 = 144\pi\text{ cm}^2$.
- $\text{Rise in level } h = \dfrac{288\pi}{144\pi}$ = **2 cm**.

### Question type 14. Percentage and ratio changes in 3D dimensions

**Idea:** If radius of a sphere increases by $x\%$, new volume factor is $\left(1 + \dfrac{x}{100}\right)^3$. For cylinder/cone: $V \propto r^2 h$.

**Example 1:** If the radius of a sphere is increased by $10\%$, find the percentage increase in its volume.
- Ratio of new radius to old $= 1.1 : 1$.
- Ratio of new volume to old $= (1.1)^3 = 1.331$.
- $\text{Percentage increase} = (1.331 - 1) \times 100$ = **33.1% increase**.

## 5. Before you practise

**Your turn:** A cube’s edge changes from 2 cm to 4 cm. By what factor do its volume and total surface area change?

**Think it through:** The edge doubles. Volume scales by $2^3=8$, and surface area scales by $2^2=4$. So the volume is multiplied by 8 and the surface area by 4.

### Quick revision

- Volume measures capacity; surface area measures covering.
- Curved/lateral area covers the sides; total surface area also includes the exposed bases.
- In melting and recasting, conserve total volume.
- For a water-level rise, displaced volume equals container base area times rise in level.

### Common mistakes

1. Using diameter where the formula expects radius.
2. Confusing vertical height with slant height in cones and pyramids.
3. Including hidden faces in the surface area of a joined solid.
4. Adding lengths, areas, or volumes with incompatible units.
5. Forgetting that dimensions scale to the second power for area and third power for volume.

## 6. Practice

1. Find the volume of a cube whose edge is $12\text{ cm}$.
2. The total surface area of a cube is $150\text{ cm}^2$. Find the length of its diagonal.
3. Find the length of the longest rod that can be placed in a room of dimensions $8\text{ m} \times 6\text{ m} \times 24\text{ m}$.
4. Find the area of the four walls of a room $10\text{ m}$ long, $6\text{ m}$ broad, and $4\text{ m}$ high.
5. A wooden cuboid of dimensions $12\text{ cm} \times 9\text{ cm} \times 6\text{ cm}$ is cut into small cubes of side $3\text{ cm}$. How many cubes are obtained?
6. Find the volume of a right circular cylinder whose base radius is $14\text{ cm}$ and height is $15\text{ cm}$. (Take $\pi = \dfrac{22}{7}$)
7. The curved surface area of a cylinder of height $20\text{ cm}$ is $880\text{ cm}^2$. Find its base radius. (Take $\pi = \dfrac{22}{7}$)
8. A cylinder has base radius $7\text{ cm}$ and height $10\text{ cm}$. Find its total surface area. (Take $\pi = \dfrac{22}{7}$)
9. Find the volume of a cone whose base radius is $21\text{ cm}$ and height is $10\text{ cm}$. (Take $\pi = \dfrac{22}{7}$)
10. A conical tent has base radius $7\text{ m}$ and height $24\text{ m}$. Find its curved surface area. (Take $\pi = \dfrac{22}{7}$)
11. Find the total surface area of a cone whose base radius is $14\text{ cm}$ and slant height is $16\text{ cm}$. (Take $\pi = \dfrac{22}{7}$)
12. Find the surface area of a solid sphere of radius $14\text{ cm}$. (Take $\pi = \dfrac{22}{7}$)
13. Find the volume of a solid sphere of radius $21\text{ cm}$. (Take $\pi = \dfrac{22}{7}$)
14. Find the total surface area of a solid hemisphere of radius $7\text{ cm}$. (Take $\pi = \dfrac{22}{7}$)
15. Find the volume of a hemisphere of radius $21\text{ cm}$. (Take $\pi = \dfrac{22}{7}$)
16. The radii of the circular ends of a frustum of a cone are $14\text{ cm}$ and $7\text{ cm}$, and its slant height is $25\text{ cm}$. Find its curved surface area. (Take $\pi = \dfrac{22}{7}$)
17. A bucket in the shape of a frustum has top radius $10\text{ cm}$, bottom radius $4\text{ cm}$, and vertical height $21\text{ cm}$. Find its capacity in $\text{cm}^3$. (Take $\pi = \dfrac{22}{7}$)
18. The base of a right prism is an equilateral triangle of side $4\text{ cm}$ and its height is $15\text{ cm}$. Find its volume.
19. A right pyramid stands on a square base of side $12\text{ cm}$. If its height is $8\text{ cm}$, find its volume.
20. A right pyramid has a square base of side $12\text{ cm}$ and height $8\text{ cm}$. Find its lateral surface area.
21. Find the volume of a regular tetrahedron of edge $12\text{ cm}$.
22. Find the total surface area of a regular tetrahedron of edge $8\text{ cm}$.
23. Three metallic spheres of radii $1\text{ cm}$, $6\text{ cm}$, and $8\text{ cm}$ are melted to form a single solid sphere. Find the radius of the new sphere.
24. A solid cylinder of radius $6\text{ cm}$ and height $12\text{ cm}$ is melted and recast into solid spheres of radius $3\text{ cm}$. How many spheres are formed?
25. A solid cube of edge $10\text{ cm}$ is cut into smaller cubes of edge $2\text{ cm}$. Find the number of smaller cubes.
26. A circus tent has a cylindrical base of radius $14\text{ m}$ and height $3\text{ m}$, surmounted by a conical roof of slant height $10\text{ m}$. Find the total canvas required. (Take $\pi = \dfrac{22}{7}$)
27. A cone is cut into two parts by a plane parallel to its base through the midpoint of its axis. Find the ratio of the volume of the full cone to the volume of the lower frustum.
28. A solid sphere is cut into two equal hemispheres. What is the percentage increase in total surface area?
29. Water flows at $10\text{ km/h}$ through a cylindrical pipe of radius $7\text{ cm}$ into a rectangular tank $28\text{ m} \times 25\text{ m}$. Find the rise in water level in the tank in $1\text{ hour}$. (Take $\pi = \dfrac{22}{7}$)
30. A solid metal sphere of radius $3\text{ cm}$ is dropped into a cylindrical vessel of radius $6\text{ cm}$ partially filled with water. Find the rise in water level.
31. If each edge of a cube is increased by $20\%$, find the percentage increase in its volume.
32. If the radius of a cylinder is increased by $10\%$ and its height is decreased by $20\%$, find the net percentage change in its volume.

## Answers

| Q | Answer | Key step |
|---|---|---|
| 1 | 1728 $\text{cm}^3$ | $V = 12^3 = 1728$ |
| 2 | $5\sqrt{3}\text{ cm}$ | $6a^2 = 150 \implies a = 5$, diagonal $= 5\sqrt{3}$ |
| 3 | 26 m | $\text{Diagonal} = \sqrt{8^2 + 6^2 + 24^2} = \sqrt{64 + 36 + 576} = \sqrt{676} = 26$ |
| 4 | 128 $\text{m}^2$ | $\text{Area of 4 walls} = 2(L + B)H = 2(10 + 6) \times 4 = 128$ |
| 5 | 24 | $\frac{12 \times 9 \times 6}{3^3} = \frac{648}{27} = 24$ |
| 6 | 9240 $\text{cm}^3$ | $V = \frac{22}{7} \times 14^2 \times 15 = 22 \times 28 \times 15 = 9240$ |
| 7 | 7 cm | $2 \times \frac{22}{7} \times r \times 20 = 880 \implies r = 7$ |
| 8 | 748 $\text{cm}^2$ | $\text{TSA} = 2 \times \frac{22}{7} \times 7 \times (7 + 10) = 44 \times 17 = 748$ |
| 9 | 4620 $\text{cm}^3$ | $V = \frac{1}{3} \times \frac{22}{7} \times 21^2 \times 10 = 4620$ |
| 10 | 550 $\text{m}^2$ | $l = \sqrt{7^2 + 24^2} = 25$, $\text{CSA} = \frac{22}{7} \times 7 \times 25 = 550$ |
| 11 | 1320 $\text{cm}^2$ | $\text{TSA} = \frac{22}{7} \times 14 \times (14 + 16) = 44 \times 30 = 1320$ |
| 12 | 2464 $\text{cm}^2$ | $\text{SA} = 4 \times \frac{22}{7} \times 14^2 = 2464$ |
| 13 | 38808 $\text{cm}^3$ | $V = \frac{4}{3} \times \frac{22}{7} \times 21^3 = 38808$ |
| 14 | 462 $\text{cm}^2$ | $\text{TSA} = 3 \times \frac{22}{7} \times 7^2 = 462$ |
| 15 | 19404 $\text{cm}^3$ | $V = \frac{2}{3} \times \frac{22}{7} \times 21^3 = 19404$ |
| 16 | 1650 $\text{cm}^2$ | $\text{CSA} = \frac{22}{7} \times (14 + 7) \times 25 = \frac{22}{7} \times 21 \times 25 = 1650$ |
| 17 | 3432 $\text{cm}^3$ | $V = \frac{1}{3} \times \frac{22}{7} \times 21 \times (10^2 + 4^2 + 10 \times 4) = 22 \times 156 = 3432$ |
| 18 | $60\sqrt{3}\text{ cm}^3$ | $\text{Base Area} = \frac{\sqrt{3}}{4} \times 16 = 4\sqrt{3}$, $V = 4\sqrt{3} \times 15 = 60\sqrt{3}$ |
| 19 | 384 $\text{cm}^3$ | $V = \frac{1}{3} \times 12^2 \times 8 = \frac{1}{3} \times 144 \times 8 = 384$ |
| 20 | 240 $\text{cm}^2$ | Slant height $= \sqrt{8^2 + 6^2} = 10$, $\text{LSA} = \frac{1}{2} \times 48 \times 10 = 240$ |
| 21 | $144\sqrt{2}\text{ cm}^3$ | $V = \frac{\sqrt{2}}{12} \times 12^3 = \frac{\sqrt{2} \times 1728}{12} = 144\sqrt{2}$ |
| 22 | $64\sqrt{3}\text{ cm}^2$ | $\text{TSA} = \sqrt{3} \times 8^2 = 64\sqrt{3}$ |
| 23 | 9 cm | $R^3 = 1^3 + 6^3 + 8^3 = 1 + 216 + 512 = 729 \implies R = 9$ |
| 24 | 12 | $N = \frac{\pi \times 6^2 \times 12}{\frac{4}{3}\pi \times 3^3} = \frac{432}{36} = 12$ |
| 25 | 125 | $N = \left(\frac{10}{2}\right)^3 = 5^3 = 125$ |
| 26 | 704 $\text{m}^2$ | $\text{Canvas} = 2 \times \frac{22}{7} \times 14 \times 3 + \frac{22}{7} \times 14 \times 10 = 264 + 440 = 704$ |
| 27 | 8 : 7 | Full cone to top cone $= 8:1$, so frustum $= 7$. Ratio $= 8:7$ |
| 28 | 50% | Sphere TSA $= 4\pi r^2$, two hemispheres TSA $= 6\pi r^2$, increase $= \frac{2\pi r^2}{4\pi r^2} \times 100 = 50\%$ |
| 29 | 22 cm | $\text{Vol} = \frac{22}{7} \times (0.07)^2 \times 10000 = 154\text{ m}^3$, rise $= \frac{154}{28 \times 25} = 0.22\text{ m} = 22\text{ cm}$ |
| 30 | 1 cm | $\text{Rise} = \frac{\frac{4}{3}\pi \times 3^3}{\pi \times 6^2} = \frac{36\pi}{36\pi} = 1$ |
| 31 | 72.8% increase | $(1.2)^3 - 1 = 1.728 - 1 = +72.8\%$ |
| 32 | 3.2% decrease | $(1.1)^2 \times 0.8 - 1 = 1.21 \times 0.8 - 1 = 0.968 - 1 = -3.2\%$ |

---

## Concise quick-reference companion

> **ASK:** boundary? surface? capacity? Pick perimeter, area, or volume.

## First decide what is being measured

Before choosing a formula, picture the question: walking around a flat shape measures its boundary; covering its inside measures area; filling a solid measures volume. For a solid's outside, use surface area and check whether the question includes the ends or bases. This choice also predicts the units: length, square units, or cubic units.

### Walk through: volume of a cylinder

Think of the cylinder as a stack of identical circular layers. One layer has area $\pi r^2$; stacking it to height $h$ gives $V=\pi r^2h$. With $r=3$ cm and $h=10$ cm, $V=90\pi$ cm$^3$.

**Sanity check:** The answer must be cubic centimetres, and increasing the height would increase the volume in the same proportion. **Your turn:** find the volume when $r=2$ cm and $h=5$ cm. *(Answer: $20\pi$ cm$^3$; $\pi(2)^2(5)$.)*

## ⚡ Shape formula cards

| Shape | Area / surface | Perimeter / volume |
|---|---|---|
| Rectangle | $A=lb$ | $P=2(l+b)$ |
| Triangle | $A=\frac12 bh$ | — |
| Circle | $A=\pi r^2$ | $C=2\pi r$ |
| Cuboid | — | $V=lbh$ |
| Cylinder | Curved area $=2\pi rh$ | $V=\pi r^2h$ |
| Cone | — | $V=\frac13\pi r^2h$ |
| Sphere | Surface $=4\pi r^2$ | $V=\frac43\pi r^3$ |

> **Unit check:** Area ends in square units; volume ends in cubic units.

```text
2D shape ──> perimeter (around) / area (inside)
3D solid ──> surface area (outside) / volume (inside)
Scale side by k ──> length k | area k² | volume k³
```

## Exam shortcut playbook

| If you spot... | Shortcut |
|---|---|
| A boundary/fence | Use perimeter or circumference, not area. |
| A painted/covered solid | Identify curved vs total surface area; check whether bases are included. |
| A scale change by $k$ | Length $\times k$, area $\times k^2$, volume $\times k^3$. |
| A solid melted and recast | Equate volumes; material amount is unchanged. |
| A circle with diameter given | Use $r=d/2$ before applying circle formulas. |
| Different measurement units | Convert all lengths to one unit before squaring/cubing. |

## Ten worked examples

### 1. Find rectangle area
**Question:** Find the area of a rectangle 18 cm by 12 cm.
- **Step by step:** Area $=18\times12=216$ square centimetres.
- **Fast way:** Multiply length by width. **Answer: $216$ cm$^2$.**

### 2. Find circle circumference
**Question:** Find circumference for radius 7 cm; use $\pi=22/7$.
- **Step by step:** $2\pi r=2(22/7)(7)=44$ cm.
- **Fast way:** Diameter is 14 cm; use $\pi d$. **Answer: $44$ cm.**

### 3. Find cylinder volume
**Question:** A cylinder has radius 3 cm and height 10 cm. Find volume.
- **Step by step:** Base area $=\pi(3)^2=9\pi$. Multiply by height 10.
- **Fast way:** $\pi r^2h=90\pi$. **Answer: $90\pi$ cm$^3$.**

### 4. Scale a solid
**Question:** A cube's side doubles. By what factor does its volume change?
- **Step by step:** New volume $(2s)^3=8s^3$.
- **Fast way:** Volume scales as the cube of the side factor: $2^3=8$. **Answer: 8 times.**

### 5. Melt and recast
**Question:** A sphere is recast into spheres with half its radius. How many small spheres are made?
- **Step by step:** Same metal means same total volume: $R^3=n(R/2)^3$, so $n=8$.
- **Fast way:** Halve each length; volume of each small sphere is $1/8$ as much. **Answer: $8$.**

### 6. Find a cuboid volume
**Question:** Find the volume of a box 8 cm long, 5 cm wide, and 3 cm high.
- **Step by step:** Multiply its three dimensions.
- **Calculation:** $V=8(5)(3)=120$. **Answer: $120$ cm$^3$.**

### 7. Find a triangle's area
**Question:** Find the area of a triangle with base 14 cm and perpendicular height 9 cm.
- **Step by step:** A triangle is half of a rectangle with the same base and height.
- **Calculation:** $A=\frac{1}{2}(14)(9)=63$. **Answer: $63$ cm$^2$.**

### 8. Find circle area from its radius
**Question:** Find the area of a circle with radius 14 cm. Use $\pi=22/7$.
- **Shortcut:** Cancel $7$ before multiplying: $\frac{22}{7}(14^2)$.
- **Calculation:** $22(28)$. **Answer: $616$ cm$^2$.**

### 9. Find cylinder volume
**Question:** Find the volume of a cylinder with radius 7 cm and height 10 cm. Use $\pi=22/7$.
- **Shortcut:** Cancel one 7: $\frac{22}{7}(7^2)(10)$.
- **Answer:** **1,540 cm$^3$**.

### 10. Scale a cube
**Question:** A cube's side is tripled. By what factor do its surface area and volume change?
- **Shortcut:** Surface scales as $k^2$; volume as $k^3$.
- **Calculation:** $3^2=9$ and $3^3=27$. **Answer: area is 9 times; volume is 27 times.**

## Quick practice

1. A rectangle is 9 cm by 4 cm. Find its perimeter. *(Answer: 26 cm; $2(9+4)$.)*
2. A circle has diameter 10 cm. Write its area in terms of $\pi$. *(Answer: $25\pi$ cm$^2$; radius is 5 cm.)*
3. A cube's side is multiplied by 2. By what factor does its surface area change? *(Answer: 4; area scales by $2^2$.)*
