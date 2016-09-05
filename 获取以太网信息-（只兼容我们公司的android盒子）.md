
	public String[] getEth() {
		String ip 		= Settings.Secure.getString(con.getContentResolver(),"eth_ip");		// ip
		String gateway 	= Settings.Secure.getString(con.getContentResolver(),"eth_route");	// 网关
		String dns 		= Settings.Secure.getString(con.getContentResolver(),"eth_dns");	// dns
		String mask 	= Settings.Secure.getString(con.getContentResolver(),"eth_netmask");// 子网掩码
		return new String[] { ip, gateway, dns, mask };
	}