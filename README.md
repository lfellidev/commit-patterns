# Commit Patterns 📜
According to the **[Conventional Commits](https://www.conventionalcommits.org)** documentation, semantic commits are a simple convention to be used in commit messages. This convention defines a set of rules to create an explicit commit history, which facilitates the creation of automated tools.

These commits will help you and your team easily understand what changes were made in the code snippet that was committed.

This identification occurs through a word and emoji that identifies if that commit is a code change, package update, documentation, visual change, test...


## Type and Description 🦄
The semantic commit has the structural elements below (types), which inform the intention of your commit to the user of your code.

- `feat` - Commits of the type feat indicate that your code snippet is including a **new feature** (relates to MINOR in semantic versioning).

- `fix` - Commits of the type fix indicate that your committed code snippet is **solving a problem** (bug fix), (relates to PATCH in semantic versioning).

- `docs` - Commits of the type docs indicate that there were **changes in documentation**, for example in the Readme of your repository. (Does not include code changes).

- `test` - Commits of the type test are used when **changes in tests** are made, whether creating, changing or deleting unit tests. (Does not include code changes)

- `build` - Commits of the type build are used when modifications are made to **build files and dependencies**.

- `perf` - Commits of the type perf serve to identify any code changes that are related to **performance**.

- `style` - Commits of the type style indicate that there were changes related to **code formatting**, semicolons, trailing spaces, lint... (Does not include code changes).

- `refactor` - Commits of the type refactor refer to changes due to **refactorings that do not change their functionality**, for example, a change in the format how a certain part of the screen is processed, but kept the same functionality, or performance improvements due to a code review.

- `chore` - Commits of the type chore indicate **updates of build tasks**, administrator configurations, packages... for example adding a package to gitignore. (Does not include code changes)

- `ci` - Commits of the type ci indicate changes related to **continuous integration**.

- `raw` - Commits of the type raw indicate changes related to configuration files, data, features, parameters.

- `cleanup` - Commits of the type cleanup are used to remove commented code, unnecessary snippets or any other form of code cleanup, aiming to improve its readability and maintainability.

- `remove` - Commits of the type remove indicate the deletion of obsolete or unused files, directories or functionalities, reducing the size and complexity of the project and keeping it more organized.


## Emoji Patterns 💈
<table>
  <thead>
    <tr>
      <th>Commit Type</th>
      <th>Emoji</th>
      <th>Keyword</th>
    </tr>
  </thead>
 <tbody>
    <tr>
      <td>Accessibility</td>
      <td>♿ <code>:wheelchair:</code></td>
      <td></td>
    </tr>
    <tr>
      <td>Adding a test</td>
      <td>✅ <code>:white_check_mark:</code></td>
      <td><code>test</code></td>
    </tr>
    <tr>
      <td>Updating a submodule version</td>
      <td>⬆️ <code>:arrow_up:</code></td>
      <td></td>
    </tr>
    <tr>
      <td>Reverting a submodule version</td>
      <td>⬇️ <code>:arrow_down:</code></td>
      <td></td>
    </tr>
    <tr>
      <td>Adding a dependency</td>
      <td>➕ <code>:heavy_plus_sign:</code></td>
      <td><code>build</code></td>
    </tr>
    <tr>
      <td>Code review changes</td>
      <td>👌 <code>:ok_hand:</code></td>
      <td><code>style</code></td>
    </tr>
    <tr>
      <td>Animations and transitions</td>
      <td>💫 <code>:dizzy:</code></td>
      <td></td>
    </tr>
    <tr>
      <td>Bugfix</td>
      <td>🐛 <code>:bug:</code></td>
      <td><code>fix</code></td>
    </tr>
    <tr>
      <td>Comments</td>
      <td>💡 <code>:bulb:</code></td>
      <td><code>docs</code></td>
    </tr>
    <tr>
      <td>Initial commit</td>
      <td>🎉 <code>:tada:</code></td>
      <td><code>init</code></td>
    </tr>
    <tr>
      <td>Configuration</td>
      <td>🔧 <code>:wrench:</code></td>
      <td><code>chore</code></td>
    </tr>
    <tr>
      <td>Deploy</td>
      <td>🚀 <code>:rocket:</code></td>
      <td></td>
    </tr>
    <tr>
      <td>Documentation</td>
      <td>📚 <code>:books:</code></td>
      <td><code>docs</code></td>
    </tr>
    <tr>
      <td>In progress</td>
      <td>🚧 <code>:construction:</code></td>
      <td></td>
    </tr>
    <tr>
      <td>Interface styling</td>
      <td>💄 <code>:lipstick:</code></td>
      <td><code>feat</code></td>
    </tr>
    <tr>
      <td>Infrastructure</td>
      <td>🧱 <code>:bricks:</code></td>
      <td><code>ci</code></td>
    </tr>
    <tr>
      <td>Task list (ideas)</td>
      <td>🔜 <code> :soon: </code></td>
      <td></td>
    </tr>
    <tr>
      <td>Move/Rename</td>
      <td>🚚 <code>:truck:</code></td>
      <td><code>chore</code></td>
    </tr>
    <tr>
      <td>New feature</td>
      <td>✨ <code>:sparkles:</code></td>
      <td><code>feat</code></td>
    </tr>
    <tr>
      <td>Package.json in JS</td>
      <td>📦 <code>:package:</code></td>
      <td><code>build</code></td>
    </tr>
    <tr>
      <td>Performance</td>
      <td>⚡ <code>:zap:</code></td>
      <td><code>perf</code></td>
    </tr>
    <tr>
        <td>Refactoring</td>
        <td>♻️ <code>:recycle:</code></td>
        <td><code>refactor</code></td>
    </tr>
    <tr>
      <td>Code cleanup</td>
      <td>🧹 <code>:broom:</code></td>
      <td><code>cleanup</code></td>
    </tr>
    <tr>
      <td>Removing a file</td>
      <td>🗑️ <code>:wastebasket:</code></td>
      <td><code>remove</code></td>
    </tr>
    <tr>
      <td>Removing a dependency</td>
      <td>➖ <code>:heavy_minus_sign:</code></td>
      <td><code>build</code></td>
    </tr>
    <tr>
      <td>Responsiveness</td>
      <td>📱 <code>:iphone:</code></td>
      <td></td>
    </tr>
    <tr>
      <td>Reverting changes</td>
      <td>💥 <code>:boom:</code></td>
      <td><code>fix</code></td>
    </tr>
    <tr>
      <td>Security</td>
      <td>🔒️ <code>:lock:</code></td>
      <td></td>
    </tr>
    <tr>
      <td>SEO</td>
      <td>🔍️ <code>:mag:</code></td>
      <td></td>
    </tr>
    <tr>
      <td>Version tag</td>
      <td>🔖 <code>:bookmark:</code></td>
      <td></td>
    </tr>
    <tr>
      <td>Test approval</td>
      <td>✔️ <code>:heavy_check_mark:</code></td>
      <td><code>test</code></td>
    </tr>
    <tr>
      <td>Tests</td>
      <td>🧪 <code>:test_tube:</code></td>
      <td><code>test</code></td>
    </tr>
    <tr>
      <td>Text</td>
      <td>📝 <code>:pencil:</code></td>
      <td></td>
    </tr>
    <tr>
      <td>Typing</td>
      <td>🏷️ <code>:label:</code></td>
      <td></td>
    </tr>
    <tr>
      <td>Error handling</td>
      <td>🥅 <code>:goal_net:</code></td>
      <td></td>
    </tr>
    <tr>
      <td>Data</td>
      <td>🗃️ <code>:card_file_box:</code></td>
      <td><code>raw</code></td>
    </tr>
  </tbody>
</table>


## 💻 Examples
<table>
  <thead>
    <tr>
      <th>Git Command</th>
      <th>Result on GitHub</th>
    </tr>
  </thead>
 <tbody>
    <tr>
      <td>
        <code>git commit -m ":tada: Initial commit"</code>
      </td>
      <td>🎉 Initial commit</td>
    </tr>
    <tr>
      <td>
        <code>git commit -m ":books: docs: README update"</code>
      </td>
      <td>📚 docs: README update</td>
    </tr>
    <tr>
      <td>
        <code>git commit -m ":bug: fix: Infinite loop on line 50"</code>
      </td>
      <td>🐛 fix: Infinite loop on line 50</td>
    </tr>
    <tr>
      <td>
        <code>git commit -m ":sparkles: feat: Login page"</code>
      </td>
      <td>✨ feat: Login page</td>
    </tr>
    <tr>
      <td>
        <code>git commit -m ":bricks: ci: Dockerfile modification"</code>
      </td>
      <td>🧱 ci: Dockerfile modification</td>
    </tr>
    <tr>
      <td>
        <code>git commit -m ":recycle: refactor: Switching to arrow functions"</code>
      </td>
      <td>♻️ refactor: Switching to arrow functions</td>
    </tr>
    <tr>
      <td>
        <code>git commit -m ":zap: perf: Response time improvement"</code>
      </td>
      <td>⚡ perf: Response time improvement</td>
    </tr>
    <tr>
      <td>
        <code>git commit -m ":boom: fix: Reverting inefficient changes"</code>
      </td>
      <td>💥 fix: Reverting inefficient changes</td>
    </tr>
    <tr>
      <td>
        <code>git commit -m ":lipstick: feat: Form CSS styling"</code>
      </td>
      <td>💄 feat: Form CSS styling</td>
    </tr>
    <tr>
      <td>
        <code>git commit -m ":test_tube: test: Creating new test"</code>
      </td>
      <td>🧪 test: Creating new test</td>
    </tr>
    <tr>
      <td>
        <code>git commit -m ":bulb: docs: Comments about the LoremIpsum() function"</code>
      </td>
      <td>💡 docs: Comments about the LoremIpsum() function</td>
    </tr>
    <tr>
      <td>
        <code>git commit -m ":card_file_box: raw: RAW Data for year aaaa"</code>
      </td>
      <td>🗃️ raw: RAW Data for year aaaa</td>
    </tr>
    <tr>
      <td>
        <code>git commit -m ":broom: cleanup: Eliminating commented code blocks and unused variables in the form validation function"</code>
      </td>
      <td>🧹 cleanup: Eliminating commented code blocks and unused variables in the form validation function</td>
    </tr>
    <tr>
      <td>
        <code>git commit -m ":wastebasket: remove: Removing unused files from the project to maintain organization and continuous update"</code>
      </td>
      <td>🗑️ remove: Removing unused files from the project to maintain organization and continuous update</td>
    </tr>
  </tbody>
</table>
