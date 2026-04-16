# Modified Strategy for Task Execution

To avoid generic service-level errors and handle tasks effectively, I will follow this modified strategy:

## 1. Incremental Development
- **Small Changes:** Break tasks into the smallest possible logical units.
- **Frequent Verification:** After each small change, I will use `list_files`, `read_file`, or run tests to verify the impact.
- **Early Commits:** I will use `submit` or mention progress frequently to avoid long-running, complex sessions that may trigger timeouts.

## 2. Breaking Debugging Loops
If I encounter an error or a test failure, I will follow these steps to avoid getting stuck:
1. **Recognize the Loop:** If I've tried to fix the same issue 3 times without success, I will stop.
2. **Halt and Re-evaluate:** I will step back and analyze why my previous attempts failed.
3. **Pivot Strategies:**
   - **Re-read Documentation:** Search for and read any relevant documentation in the codebase.
   - **Deeper Error Analysis:** Explain *why* the failure is happening before making more changes.
   - **Simplify:** Create a minimal test case to isolate the bug.
   - **Google Search:** Look for common external solutions.
   - **Reset:** Revert changes to a known good state and start with a new hypothesis.
   - **Knowledgebase Lookup:** Use the `knowledgebase_lookup` tool for specific guidance.
   - **Ask User:** If I'm still stuck after trying these strategies, I will ask for help.

## 3. Proactive Environment Verification
- I will regularly check the status of my tools and the availability of the environment.
- I will ensure I have all necessary dependencies before starting a major task.

By following this strategy, I will be more resilient to transient errors and more effective at delivering high-quality solutions.
