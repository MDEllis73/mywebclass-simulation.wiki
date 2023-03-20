Epic: Automated Site Performance Testing with Playwright

User story: As a site owner, I want to automatically measure my site's performance to identify and address any performance issues, so that my site is optimized for speed and user experience.
[8 Points]

Positive situation: By using automated tests to measure site performance, the site owner can continuously monitor and optimize their site over time, resulting in a highly optimized and efficient site that loads quickly and provides a great user experience.

Negative situation:The automated tests encounter a technical issue that prevents them from executing, delaying the site owner's ability to optimize the site's performance.

Task: Create a test plan for automated performance testing with Playwright

Acceptance Criteria:
1. Provide clear feedback on how to address any performance issues.
2. Run tests regularly and automatically to monitor performance over time.
3. Ensure easy access to test results and reports.
4. Tests should not significantly impact site performance.
5. Site speed and user experience should improve after addressing any performance issues detected by the automated tests.

Website Performance Report
![image](https://user-images.githubusercontent.com/123077642/226474793-2323da26-d663-4114-bb38-90b49878fdcc.png)

Generated Report
![image](https://user-images.githubusercontent.com/123077642/226475237-3a791445-c51a-4e60-9891-7a3617e2cf36.png)
* Everything went green. But, the lighthouse-report file was blank may be due to the following situations:
1. Lighthouse did not find any issues: If your website is well-optimized and follows best practices, Lighthouse may not find any issues to report. In this case, the report may appear blank, but that's actually a good thing!
2. Lighthouse failed to collect data: If Lighthouse was unable to collect data for your website, the report may also appear blank. This could be due to network issues, website downtime, or other technical issues. In this case, you can try running Lighthouse again to see if it can collect data successfully.
3. Lighthouse did not generate a report: If you specified an incorrect URL or output path, Lighthouse may not have generated a report. Double-check your configuration and make sure everything is correct.
4.Lighthouse encountered an error: If Lighthouse encountered an error during the audit process, it may not have generated a report. Check the command output for any error messages and address them accordingly. 

I think the it's because the website itself does not have any traffic and could not generate any performance report.

Duration: 6 hours