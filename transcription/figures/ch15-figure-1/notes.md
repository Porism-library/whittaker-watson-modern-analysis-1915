# ch15-figure-1: notes

- Figure is 854 x 475 units. All strokes are about 4 units wide (thickness 3.5).
- The segment from -1 to 1 is at y = 211, from x = 268 to x = 638. The z dot is at (136, 325.5), radius about 3.
- I traced both contours with `sample` every 10 units along columns and rows. I followed them through three crossings: (555,243) just above the segment near 1; (189,241.5) just below and right of z; (80,372) at the upper left.
- First contour: A, then left over the top (arrow pointing left near x = 488), down the left of z, right under z and above the segment (arrow pointing right near x = 470), across the segment at about x = 582, under 1 and back to A.
- Second contour: A, then over 1, down across the segment at about x = 533 and left below it (arrow pointing left near x = 411), up past the right side and top of z, down the far left, along the bottom (arrow pointing right near x = 419), back to A.
- Each contour is split into spline pieces at its arrowhead tips, so the arrowheads come from `arrows="1"` at the piece ends. The scan's arrowheads are open two-stroke barbs; PreFigure draws filled heads. I enlarged them with `arrow-width="5"`.
- At A the scan leaves a small gap. The two upper strokes end at (765.5,213) and the two lower ones at (765,206.5), and I drew them that way. The label A is to the right, centred at (790,209).
- Labels: z (italic), -1, 1 and A. I zoomed on each and set them at scale 2.2 to match the scan's size. I could not decide whether the scan's A is upright or italic, so it is set as math italic, `A`.
- I left out the small speck at about (296,380) because it looks like dirt on the scan.
- The text does not name which contour is which. "First" and "second" are my order, from the top path of A.
