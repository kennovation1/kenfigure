---
title: Connect Kenfigure to Benchling AI
layout: default
toc: true
---

[Kenfigure home](https://kenfigure.com) · [Kenfigure MCP server](mcp.html)

# Connect Kenfigure to Benchling AI

*Included with [Kenfigure Pro™](kenfigure_pro.html) · Go2 Software LLC*

Benchling AI can use Kenfigure's tools through an AI connector. A tenant admin adds the connector
once, and then each person who wants it connects with their own Kenfigure account.

## What you need

- A Kenfigure Pro subscription for your Benchling tenant.
- A Benchling tenant admin to add the connector.
- A Kenfigure account with access to the tenant, for each person who connects. It's the same
  account you use for Kenfigure Diagram. If you don't have one, email info@go2.software.
- To lint your Git repository: the repository set up in the Kenfigure Tool app. See
  [Schema lint](mcp_lint.html#what-you-need).

## For the tenant admin

You do this once per tenant.

1. Go to **Tenant Admin Console > Settings > AI Connectors**. Under **Custom AI Connectors**, click
   **Add AI Connector**.
2. Fill in the form and click **Add**:
   - Name: `Kenfigure`
   - Server URL: `https://canvas.kenfigure.com/mcp`
   - Transport Type: **Streamable HTTP**
   - Authentication type: **OAuth**
   - Leave **Manual OAuth registration** closed. You don't need it.

   ![Screenshot: the Add AI Connector form filled in for Kenfigure](images/mcp_add_connector.png)
3. Kenfigure is now listed as **Needs setup**. Open its **...** menu and choose **Manage tools**.

   ![Screenshot: the Manage tools choice in the connector's menu](images/mcp_manage_tools.png)
4. Click **Authenticate**. On the Kenfigure page, sign in, choose the Kenfigure tenant to use, and
   click **Connect**.
5. Back in Benchling, click **Grant All**, or choose the access for each tool. Then click **Save**.

Kenfigure is now available to the people in your tenant, but it isn't turned on for them. Each
person connects as described next.

## For each user

You do this once.

1. In the Benchling AI panel, open the menu and choose **AI Connectors**.
2. On the **Available** tab, click **Connect** next to Kenfigure.

   ![Screenshot: Kenfigure on the Available tab of AI Connectors](images/mcp_user_connect.png)
3. Click **Continue**. Kenfigure's sign-in page opens in a new tab. Sign in with your own Kenfigure
   account, choose the tenant, and click **Connect**. If you're the admin who added the connector,
   Benchling may skip this step.
4. Check the tool permissions and click **Save**. Kenfigure moves to the **Connected** tab.

## Try it

Mention Kenfigure in your request. For example:

- "Use Kenfigure to lint our Git repository."
- "Use Kenfigure to lint this YAML:" followed by the YAML.

![Screenshot: Benchling AI showing the result of a Kenfigure lint of a Git repository](images/mcp_benchling_lint.png)

Benchling AI can use all four [tools](mcp.html#tools). The feature flag tools are a better fit for
a coding assistant, which can read and write the files in your repository.

## If something goes wrong

- **The page says your Benchling tenant isn't one of your Kenfigure tenants.** You're connecting
  from a tenant that your Kenfigure account doesn't include, such as a sandbox. Continue only if
  the tenant belongs to your organization and you started the connection there.
- **The page says your account has no active Kenfigure tenant.** Email info@go2.software and let
  us know which Benchling tenant you use.
- **A tool says it isn't enabled for your tenant.** The tools are part of Kenfigure Pro. See
  [Enable Kenfigure features](feature_enablement.html).
- **Kenfigure asks you to sign in again.** Connections end after 90 days without use, after a year
  in any case, and when you change your Kenfigure password. Connect again.

Questions or feedback: info@go2.software.
