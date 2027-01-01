# Project Instructions

Use with the [EPIC Workflows](https://professional-analytics.github.io/epic/).
If your machine is not ready, complete [Setup](https://professional-analytics.github.io/setup/) first.

## Goal

Apply **signal design** to transform raw system measurements
into useful indicators of operational behavior.

## Explore the Example Project

Follow [E. Explore](https://professional-analytics.github.io/epic/explore/).

Explore how the example:

- Reads system metrics using Polars.
- Calculates error rate from requests and errors.
- Calculates average latency per request.
- Handles division by zero.
- Creates new signal columns.
- Saves the resulting signals as a CSV artifact.

Consider why the derived signals may be more informative
than the original measurements.

## Perform a First Technical Modification

Follow [P. Perform](https://professional-analytics.github.io/epic/perform/).

IMPORTANT: New repository name:
**cintel-03-signal-design-custom**.

VERIFY: You have completed git add-commit-push to GitHub at least twice.

### Your Project Works Like the Example

Ensure your new custom project runs like the example.

Verify that key files have been updated to use **your GitHub account** and
the **new custom repository name**.

### Make a Technical Modification

Add at least one new signal.

For example, calculate the proportion
of successful requests:

    success_rate = (requests - errors) / requests

Handle observations with zero requests appropriately.

Verify the new signal and explain what it measures.

## Implement a Custom Project (Using These Techniques)

Follow [I. Implement](https://professional-analytics.github.io/epic/implement/).

**Your problem:** Investigate how service reliability
relates to request volume.

You may use the example dataset with a new analytical
question or choose another appropriate dataset.

Investigate whether service reliability differs
between observations with higher and lower request volumes.

- Define how request volumes will be grouped.
- Calculate useful reliability signals.
- Compare the observations.
- Save the resulting signals and comparisons.
- Interpret what the signals reveal.

You may apply the same techniques to a different
monitoring scenario if preferred.

## Communicate Results Professionally

Follow [C. Communicate](https://professional-analytics.github.io/epic/communicate/).

Use `docs/index.md` to report:

- Data and operational question.
- Signals designed and their calculations.
- Technical modifications.
- Results and a relevant visual.
- Interpretation and limitations.

Include a clickable link to your repository and artifacts.

## Success

- [ ] README.md project-specific links use **your GitHub account**
- [ ] README.md project-specific links use **your custom repository name**.
- [ ] docs/index.md project-specific links use **your GitHub account**
- [ ] docs/index.md project-specific links use **your custom repository name**.
- [ ] pyproject.toml `name` has been changed to use **your custom repository name**.
- [ ] The `src/cintel` folder reflects your authorship and custom work.
- [ ] All necessary commands are provided and work successfully.
- [ ] Links to the EPIC Workflows remain unchanged.
- [ ] Commit history shows **at least** the git add-commit-push history required in the instructions.

---

[◄ Back to Home](index.md)
