#!/usr/bin/env python

import os
import commands
import time
import sys
import json
import pdb
import re
import argparse


class PapTool():
	
	LogFileName="pap.log"
	ScrptName = ""
	IpList = []

	def LogOut(self, isRecordTime=True, log=""):
		with open(self.LogFileName, 'a') as f:
			if isRecordTime:
				strTime=time.strftime('%Y-%m-%d %H:%M:%S ', time.localtime(time.time()))
				f.write( strTime + log + "\n" )
			else:
				f.write( log + "\n")
				

				
	def LogPrint(self, log=""):
		strTime=time.strftime('%Y-%m-%d %H:%M:%S', time.localtime(time.time()))
		print( strTime + " " + log )
	
	def checkIp(self, ipList):

		for ip in ipList:			
			if not re.match("^\d+\.\d+\.\d+\.\d+$", ip, flags=0):
				err = "checkIp failed, %s" % ip
				self.LogOut(True, err)
				self.LogPrint(err)
				return err
				
		if len(ipList) == 0:
			err = "checkIp failed, ip is none."
			self.LogOut(True, err)
			self.LogPrint(err)
			return err
			
		return None
	
	def start(self):

		if self.checkIp(self.IpList):
			exit(1)
		
		while True:		
			
			for ip in self.IpList:
				# curl -k -X GET https://172.30.16.172:2379/health 
				# {"health": "true"}
				cmd = "curl -k -s -m 3 -X GET https://%s:2379/health" % ip
				(status, output) = commands.getstatusoutput( cmd )				
				if status:
					err = "check health failed, cmd: %s, Connection timed out." % cmd
					self.LogOut(True, err)
				elif output:
					try:
						outputJson = json.loads(output)
						try:
							Response = outputJson.get("health")
							if Response:
								err = "check health success, cmd: %s, health: %s" % (cmd, Response)
								self.LogOut(True, err )
						except:
							err = "check health failed, cmd: %s, %s" % (cmd, output)
							self.LogOut(True, err )
					except:
						err = "check health failed, cmd: %s, err:%s." % (cmd, output)
						self.LogOut(True, err )
			
			time.sleep(1)
			
	def stop(self):
		cmd = " kill -9 `ps -ef |grep %s |grep -v \"grep\" | awk '{print $2}'`" % papTool.ScrptName
		(status, output) = commands.getstatusoutput( cmd )				
		if not status:
			info = "%s is stoped" % papTool.ScrptName
			self.LogPrint(info)
			return
		else:
			info = "%s stop failed, %s" % (papTool.ScrptName, output)
			self.LogPrint(info)
			return

if __name__ == "__main__":
	
	parser = argparse.ArgumentParser(version='v1.0')

	parser.add_argument('--ips', action='store', dest='ip_list',
			nargs='+',
			help='set ip list')
			
	parser.add_argument('--cmd', action='store', dest='cmd',
			nargs=1,
			help='start | stop')
			
	results = parser.parse_args()
	
	papTool = PapTool()
	papTool.ScrptName = sys.argv[0]
	
#	pdb.set_trace()	

	if results.ip_list:
		papTool.IpList = results.ip_list

	if results.cmd:
		if results.cmd[0] == "start":
			papTool.start()
			exit(0)
		elif results.cmd[0] == "stop":				
			papTool.stop()
			exit(0)
	
	print "python %s -h" % sys.argv[0]

	


