# TakoHR Motion Design

## 1. Motion principles

Motion explains change, confirms input and preserves spatial continuity. It never delays a task, never changes a value the user is reading, and never runs for decoration.

- Feedback within 150ms.
- Content enters in 180 to 240ms.
- Panels and sheets finish under 300ms.
- Use ease-out for entrances, ease-in-out for movement, linear for progress.
- Respect reduced-motion settings on both platforms.

## 2. Tokens

| Token | Value | Use |
|---|---|---|
| `--duration-fast` | 120ms | press, hover, icon state |
| `--duration-base` | 180ms | tabs, dropdowns, small reveals |
| `--duration-page` | 220ms | page content enter |
| `--duration-panel` | 280ms | side panel and sheet |
| `--ease-out` | `cubic-bezier(0.23, 1, 0.32, 1)` | entrances, feedback |
| `--ease-in-out` | `cubic-bezier(0.77, 0, 0.175, 1)` | movement |

Mobile mirrors the same values in `src/utils/motion.ts`.

## 3. Technologies

- Web: CSS transitions and keyframes, Radix data-state animation hooks, no new dependency.
- Mobile: React Native `Animated` with the native driver, plus native stack and bottom tab transitions. No Reanimated dependency was added.
- Reduced motion: `prefers-reduced-motion` on web and `AccessibilityInfo.isReduceMotionEnabled` on mobile.

## 4. Web components updated

- Sidebar: active keyline scale-in, 150ms row feedback, press scale.
- Topbar: command palette and dropdown inherit dialog and popper timing.
- Page content: `.page-enter` fades and lifts 6px on route change, keyed by pathname.
- Buttons: 150ms colour and transform, 0.985 press scale.
- Inputs: 150ms border and focus ring.
- Tabs: active trigger transition, content fade and 4px lift.
- Sheets: overlay fade 200ms, panel slide 300ms, custom ease-out.
- Dialogs: 200ms fade and 0.98 scale, no stacked slide animation.
- Dashboard: animated team count, animated approval counts, progress bars transition width over 500ms, no financial values animated.
- Skeletons: `.skeleton` shimmer available for data loading states.

## 5. Mobile components updated

- Screen transitions use the native stack defaults.
- Bottom tabs keep native platform transition and active colour change.
- Home content enters in four staggered groups, 60ms apart.
- Clock-in button scales to 0.985 while pressed.
- Service tiles scale and reduce opacity on press.
- Leave type cards use native press feedback.
- Modals keep fade presentation, which avoids competing with the native stack.

## 6. Workflow-specific motion

### Attendance

- Date change fades the stats strip with `.page-enter` while the table stays mounted, so list context and scroll position are preserved.
- Exception queue items are real buttons with 150ms background feedback and a 0.995 press scale. Selecting one opens the existing detail dialog, which uses the shared dialog timing.
- Rows are not animated when the dataset refreshes.

### Payroll

- A four-step run indicator communicates the real backend state: calculate, review, approve, pay.
- The progress line animates width over 500ms between steps.
- Counts are derived from actual payroll statuses; no step is advanced by a timer or a simulated operation.
- Selecting an employee opens a payroll sheet with earnings, deductions, status and the next allowed action.
- Approve and pay actions update the sheet status and the step indicator after the API succeeds.
- Financial amounts are never count-up animated and never pass through intermediate values.

### Expense review

- Expense rows are selectable and open the existing review dialog; action buttons stop propagation so review is not opened twice.
- Receipt preview and approval dialogs inherit the shared dialog fade and scale.
- Approval and rejection still use the existing confirmation path.

## 7. Haptic feedback

`expo-haptics` 15.0.8 is installed with Expo SDK 54 through `expo install`, confirming version compatibility.

- Light impact: clock-in button, selected row actions.
- Success notification: confirmed clock-in, leave submission, OT submission, expense submission, login, approval.
- Error notification: failed clock-in, failed submissions, failed approval.
- Haptics are skipped when the system reports reduce motion enabled.
- No haptics run for decorative taps or passive navigation.

## 8. Reduced motion

- Web: all animations and transitions collapse to 0.01ms under `prefers-reduced-motion: reduce`.
- Mobile: `FadeIn` shows content immediately and skips transforms when reduce motion is enabled.
- Animated counters jump straight to the final value.
- No motion is required to understand a state change; labels and colours carry the same meaning.

## 9. Performance

- Only `transform`, `opacity`, colour and `width` are animated.
- No large blur or shadow animation.
- Tables do not animate rows on data updates.
- Counters use one `requestAnimationFrame` loop per component and stop at the final value.
- Panels do not remount background content.

## 10. Verified

- Web type check, production build and tests pass.
- Mobile type check and Android export pass.
- Employee 360 and Leave Review panels open and close with the sheet animation.
- Payroll step indicator reflects the real draft, approved and paid counts.
- Payroll employee sheet opens with the shared slide timing.
- Attendance date changes fade the summary without remounting the table.
- Expense rows open the existing review dialog with a single click.
- Command palette, tabs and dialogs use the new timing.
- Reduced-motion CSS rule is present and counters check the media query.
- Mobile haptics compile against Expo SDK 54 and are skipped under reduce motion.
- Android emulator run with the Metro bundle: login, home, leave form, approval list and approval detail all render with no `E ReactNativeJS` or fatal error.
- Leave form validation shows the error dialog with the danger styling and fires the error haptic path.
- Approval list shows only requests awaiting approval; the pending badge counts all four real pending items.
- Approval detail uses the shared white header, canvas body and semantic success and danger action buttons.

## 11. Limitations

- Mobile motion uses core `Animated`, so shared element transitions between screens are not implemented.
- Haptics are implemented for attendance, submissions, login and approvals, but not for every navigation tap.
- Haptic feel cannot be confirmed on an emulator; only module load and no-crash are verified.
- Scroll-linked motion is not used.
- Payroll progress reflects backend status only; no artificial progress animation exists.
