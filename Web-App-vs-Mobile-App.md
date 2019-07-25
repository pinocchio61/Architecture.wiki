## Title: Web App vs Mobile App

## Context
Originally, we decided to build a mobile app for both attendees and organizers, and a web app for visitors to browse verified content. However, after we investigated possible solutions of identity management tools, we found a single web app might also be a solution to support attendees and organizers. 

## Investigation of different choices
<table>
<thead>
  <tr>
    <td></td>
    <td>Mobile app + Web app</td>
    <td>Web app</td>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Pros</td>
    <td>
      <ol>
        <li>Access to lower-level APIs (client-side information e.g. mobile device ID)</li>
      </ol>
    </td>
    <td>
      <ol>
        <li>Shared codebase</li>
        <li>The user can have multiple options of wallets</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>Cons</td>
    <td>
      <ol>
        <li>Maintain different codebases</li>
        <li>Have to download 2 mobile apps (Pinocchio and identity management tool)</li>
        <li>Communicate with ETH node at backend (Node.js required, cannot use DJango)</li>
        <li>Most DApps are developed in web app (more developing supports are provided)</li>
      </ol>
    </td>
    <td>
      <ol>
        <li>UX</li>
        <li>Cannot get unique device ID (possible solution: cookies, but insecure)</li>
      </ol>
    </td>
  </tr>
</tbody>
</table>

## Decision
This section describes our response to these forces. It is stated in full sentences, with active voice. "We will ..."

## Status
proposed/accepted/rejected/deprecated/superceded(reference)

## Consequences
This section describes the resulting context, after applying the decision. All consequences should be listed here, not just the "positive" ones. A particular decision may have positive, negative, and neutral consequences, but all of them affect the team and project in the future.
