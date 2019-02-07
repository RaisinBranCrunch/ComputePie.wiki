# Welcome to the ComputePie wiki!
> Test
***
`<%@ Page Language="C#" AutoEventWireup="true" Title = "Fire Conference --- Login" MasterPageFile="~/Site.master" Inherits="FireConference.LogIn" Codebehind="LogIn.aspx.cs" %>
<asp:Content ID="Content2" ContentPlaceHolderID="head" Runat="Server">
	<script type="text/javascript">
		//        window.history.forward();
		//        if (window.history.forward(1) != null)
		//            window.history.forward(1);
		javascript: window.history.forward(1);
	</script>
</asp:Content>
<asp:Content ID="Content1" ContentPlaceHolderID="MainContent" runat="Server">
	<div id="main">
		<table id="Table1" width="750" style=" padding:20px;">
			<tr>
				<td align="center">
					<fieldset style="width:600px; margin-bottom:20px;margin-top:20px;">
						<legend>Fire Conference Login</legend>
						<table id="Table2" width="300">
							<tr style="padding-bottom:10px">
								<td style=" padding:10px">
									<asp:label id="Label1" runat="server">Username:</asp:label>&nbsp;
								</td>
								<td>
									<asp:textbox id="txtUsername" runat="server" Width="146px"></asp:textbox>
								</td>
							</tr>
							<tr>
								<td style=" padding:10px">
									<asp:label id="Label2" runat="server">Password:</asp:label>&nbsp;&nbsp;
								</td>
								<td>
									<asp:textbox id="txtPassword" runat="server" TextMode="Password" Width="146"></asp:textbox>
								</td>
							</tr>
							<tr>
								<td colspan="2" style=" padding:10px">
									<asp:Button id="btnLogin" runat="server" Text="Submit" Width="97px" onclick="btnLogin_Click"></asp:Button>
								</td>
							</tr>
						</table>
					</fieldset>
				</td>
			</tr>
			<%-- </table>
        <table >--%>
			<tr>
				<td align="center">
					<asp:Label id="Label3" runat="server" Font-Size="Medium" Font-Bold="true" Text="To register for the 2018 conference, you must create a new account."></asp:Label>
			<tr>
				<td>
					<asp:Label id="lblStatus" runat="server" ForeColor="Red"></asp:Label>
				</td>
			</tr>
			<tr>
				<td><br /></td>
			</tr>
			<tr>
				<td></td>
			</tr>
			<tr>
				<td align="right"> <a id="linkForget" class="divideTxt" runat="server" href="~/UnsecurePages/ForgetPassword.aspx">Forgot
						Password?</a>
					<a id="linkNewAccount" class="divideTxt" runat="server" href="~/UnsecurePages/NewAccount.aspx">Create New Account</a></td>
			</tr>
		</table>
	</div>
</asp:Content>`