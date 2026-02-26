# Fix

<!--
This template helps create clear and actionable reports for Orpheus Home.
Focus on reproducible issues and community impact.
-->

## Overview

### Title
<!-- A clear, concise title that describes the problem -->

### Type
<!-- Select one option by placing 'x' in the brackets -->
- [ ] Bug fix
- [ ] Security fix
- [ ] Performance fix
- [ ] Regression fix

### Severity
<!-- Select severity level based on community impact -->
- [ ] Critical (safety, security, or solution unusable)
- [ ] High (major functionality broken)
- [ ] Medium (minor functionality affected)
- [ ] Low (cosmetic or edge case)

---

## Problem description

### Summary
<!-- Summarize the issue concisely -->

### Impact on community
<!--
Describe how this problem affects:
- Contributors and maintainers
- People using the software
- The broader ecosystem
-->

### Environment
<!-- Provide relevant environment details -->
- **Operating system**: <!-- e.g., Ubuntu 22.04, macOS 14.1, Windows 11 -->
- **Browser**: <!-- e.g., Firefox 120, Chrome 119, Safari 17 -->
- **Version**: <!-- e.g., v1.2.3, commit sha, branch name -->

---

## Reproduction

### Steps to reproduce
<!--
Provide clear, numbered steps that consistently reproduce the issue.
Include specific actions, inputs, or interactions.
-->

1. <!-- Step 1 -->
2. <!-- Step 2 -->
3. <!-- Step 3 -->

### Current behavior
<!-- What actually happens -->

### Expected behavior
<!-- What should happen instead -->

### Frequency
<!-- How often does this occur? -->
- [ ] Always (100%)
- [ ] Often (75-99%)
- [ ] Sometimes (25-74%)
- [ ] Rarely (<25%)

---

## Evidence

### Logs and output
<!--
Paste relevant logs, error messages, or console output.
Use code blocks (```) for readability.
-->

```
<!-- Paste logs here -->
```

### Screenshots or recordings
<!-- Attach or link to visual evidence if applicable -->

### Minimal example
<!--
Provide the smallest possible example that demonstrates the issue.
Include code, configuration, or data that reproduces the problem.
-->

---

## Investigation

### Possible root cause
<!-- If you have insights into what might be causing this -->

### Suggested solution
<!-- If you have ideas for how to fix this -->

### Related code
<!-- Link to relevant files, functions, or modules -->

### Workaround
<!-- Any temporary workaround that helps others -->

---

## Acceptance criteria

### Fix validation
<!-- How to verify the fix works -->
- [ ] **Given** [reproduction scenario], **when** [fix is applied], **then** [issue is resolved]
- [ ] **Given** [edge case], **when** [tested], **then** [no regression occurs]

### Quality requirements
- [ ] **Testing**: Automated test added to prevent regression
- [ ] **Documentation**: Updated if behavior changes
- [ ] **Performance**: No performance degradation introduced

---

## Definition of done

### Fix standards
- [ ] Root cause identified and addressed
- [ ] Code follows project standards and style guidelines
- [ ] Review completed by at least one maintainer
- [ ] Regression test written and passing
- [ ] Manual testing completed
- [ ] No new issues introduced

### Documentation
- [ ] Fix documented in changelog or release notes
- [ ] Documentation updated if behavior changed

---

## Related work

### Relationships
<!-- Link to related issues or discussions -->
- **Fixes**: <!-- Original issue this addresses -->
- **Related to**: <!-- Similar issues or patterns -->
- **Blocks**: <!-- Issues waiting for this fix -->
- **Caused by**: <!-- Changes that introduced this problem -->

---

## Additional context

### Similar issues
<!-- Reference similar problems in this or other projects -->

---

/label ~"fix"
